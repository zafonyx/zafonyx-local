# M1 — Cofre seguro para segredos

| | |
|---|---|
| **Releases** | 2.2.0 – 2.2.7 |
| **Status** | Shipped |
| **Depende de** | M0 |
| **Desbloqueia** | M2, M3 |
| **Tema** | Deixar de tratar segredos em texto claro como texto imutável; adicionar o autenticador integrado |

---

## 1. Objetivo

Tornar o próprio tratamento de segredos pelo aplicativo defensável antes de adicionar custódia de chaves em hardware:

- Uma senha ou PIN descriptografado reside em um buffer de bytes apagável, não em um valor de texto imutável.
- Segredos copiados não permanecem na área de transferência indefinidamente.
- Sementes de autenticador recebem a mesma proteção que as senhas e podem ser vinculadas a uma entrada de conta.
- O produto recebe um nome seguro para lançamento.

O M1 não altera onde a chave do cofre reside; isso é o M2.

---

## 2. Problema

O M0 mantinha senhas descriptografadas em valores de texto imutáveis. Texto imutável não pode ser zerado, então uma senha poderia sobreviver na memória até a coleta de lixo — e em um dump de falha depois disso. Três lacunas concretas:

1. A entrada de segredos passava por widgets comuns de edição de texto.
2. Segredos copiados permaneciam na área de transferência indefinidamente.
3. O cofre tinha senhas, mas nenhum suporte a códigos de verificação, então os usuários mantinham um segundo aplicativo autenticador.

---

## 3. Design

### 3.1 Autenticador integrado

**Modelo de registro** (nível de produto):

Um registro de autenticador contém um identificador único, um rótulo e emissor para exibição, o segredo como
texto cifrado sob a mesma proteção de uma senha, o algoritmo, a contagem de dígitos e o período para que
códigos importados continuem correspondendo à sua origem, uma referência opcional a uma entrada de conta vinculada e um
horário da última atualização.

- Novos segredos usam por padrão os parâmetros padrão de código de uso único.
- Contas importadas mantêm seu próprio algoritmo, contagem de dígitos e período para que os códigos gerados correspondam ao
  aplicativo de origem.
- Registros de autenticador residem em seu próprio armazenamento; uma entrada de conta mantém apenas uma referência não secreta.
- O vínculo é bidirecional: vincular, desvincular, renomear e mover mantêm ambos os lados consistentes. Referências obsoletas são limpas no carregamento.

**Superfície de importação:**

- Gerar um novo segredo, colar um segredo existente ou colar um URI de provisionamento padrão.
- Escanear um QR de pareamento no celular; câmera ou seleção de imagem no desktop.
- Importação em massa a partir do formato de exportação de um autenticador conhecido, com uma lista de revisão antes de qualquer confirmação.
- Supressão de duplicatas por segredo ou emissor + rótulo.
- Contas baseadas em contador de uma exportação são ignoradas com um aviso; um segredo parcialmente analisado nunca é armazenado.

**Navegação:**

O autenticador é um destino próprio no desktop. No celular, ele é acessado a partir das páginas de Títulos
e gerador, em vez de ocupar um slot próprio na barra inferior.

**Integração:**

- Uma entrada de conta pode anexar, criar ou desvincular um registro de autenticador.
- Uma entrada vinculada pode copiar o código atual sem abrir a tela do autenticador.
- A busca rápida oferece uma segunda ação de cópia apenas quando uma entrada está vinculada.
- Todas as cópias passam pelo serviço de área de transferência.

### 3.2 Tratamento de segredos apenas em bytes

- Um segredo descriptografado é mantido em um buffer de bytes apagável e zerado quando não é mais exibido.
- Cada buffer tem exatamente um proprietário. Auxiliares emprestam; apenas o proprietário limpa.
- Nenhum segredo descriptografado é convertido em um tipo de string imutável em nenhum ponto do fluxo do cofre.
- O registro em log registra apenas ciclo de vida e erros, nunca conteúdos.

**Entrada de PIN:**

- A entrada de PIN usa um teclado numérico dedicado em vez de um campo de texto geral, para que os dígitos nunca
  sejam mantidos em um valor de texto comum enquanto o usuário digita.
- Os dígitos são mantidos em um buffer apagável durante toda a vida da entrada.
- A verificação de PIN opera diretamente sobre bytes em vez de sobre um valor de texto.

**Entrada de senha livre:**

- Um campo de senha seguro dedicado não entrega o valor a um campo de texto comum enquanto o usuário está editando.
- Alternância ocultar / revelar, suporte a colar e limpeza opcional da área de transferência após colar.
- Ao salvar, o buffer vai direto para o caminho de criptografia e é limpo imediatamente depois. Sem ida e volta por texto.
- Telas de login na nuvem ainda podem usar entrada de texto comum; elas estão fora do cofre.

**Rejeitado:** isolamento off-heap ou de memória bloqueada para entrada de segredos. A opção disponível cobria apenas
celular, enquanto o produto é voltado ao desktop. Risco residual aceito: o buffer é apagável, mas não off-heap.

### 3.3 Higiene da área de transferência

- Um único serviço de área de transferência é o único caminho de cópia para segredos.
- Configuração opcional: sobrescrever a área de transferência com texto aleatório e depois limpá-la após um curto atraso.
- O histórico da área de transferência da plataforma é purgado onde o SO permite.
- O mesmo serviço atende contas, busca rápida e códigos de autenticador.

### 3.4 Reforço de tela e diagnóstico

- Capturas de tela e gravação de tela são bloqueadas onde o SO permite, incluindo a prévia de aplicativos
  recentes no celular.
- Builds de release recusam iniciar com um depurador anexado; a verificação ocorre antes de abrir o cofre ou qualquer chave armazenada.
- O relatório de falhas é opcional e exclui conteúdos do cofre, senhas, área de transferência e PINs.
- Nenhum segredo é gravado em um log, um relatório de falhas ou um arquivo de diagnóstico.

### 3.5 Trabalho de qualidade de release

- Inicialização automática no login do SO.
- Um canal de suporte no aplicativo.
- **2.2.6 — renomeação do produto.** O nome voltado ao usuário mudou. A identidade do pacote foi preservada para que
  as atualizações mantenham os dados do cofre e as compras.
- **2.3.3 — controles da área de transferência.** A entrega armada protege a cópia automática no Windows sem
  escrever na área de transferência; os tempos de vida da área de transferência são limitados por tipo de cópia, e uma chave de desativação da área de transferência
  impede a cópia; a busca rápida aprende quais tipos de entrada e identificadores ocultar.

---

## 4. Decisões e alternativas rejeitadas

| Decisão | Por quê |
|----------|-----|
| Registros de autenticador separados, não campos em uma entrada de conta | Um segredo pode existir sem uma entrada; uma entrada precisa apenas de uma referência não secreta |
| Parâmetros importados respeitados por registro | Caso contrário, códigos importados diferem silenciosamente do aplicativo de origem |
| Nenhuma nova aba inferior no celular | A barra já está cheia; links a partir de Títulos e do gerador são suficientes |
| Segredos apenas em bytes, não isolamento off-heap | O suporte off-heap não cobria o desktop; risco residual documentado |
| Migração de autenticador apenas para importação | Exportar de volta para outros aplicativos estava fora do escopo |
| Sobrescrever e depois limpar a área de transferência | Uma limpeza simples pode deixar o valor recuperável por gerenciadores de área de transferência |
| Renomear sem alterar a identidade do pacote | Preservar atualizações no local, compras e continuidade do cofre |

---

## 5. Componentes

| Responsabilidade | Papel |
|---------------|------|
| Registros de autenticador | Modelo de registro, manutenção de vínculos, mesclagem, recriptografia na importação |
| Geração e análise de códigos | Algoritmos padrão de código de uso único e URIs de provisionamento |
| Captura de QR | Câmera no celular, câmera ou seleção de imagem no desktop |
| UI do autenticador | Lista, detalhe, editor, revisão de importação |
| Buffers seguros | Buffers apagáveis de bytes e dígitos, um proprietário cada |
| Entrada protegida | Teclado de PIN e campo de senha seguro |
| Serviço de bloqueio | Verificação de PIN sobre bytes |
| Serviço de área de transferência | O único caminho de cópia de segredos, com limpeza automática |
| Navegação | Destinos e índices |

---

## 6. Security properties

- [x] Um usuário pode gerar um segredo, colar um segredo ou URI de provisionamento, escanear um QR e importar em massa de um autenticador conhecido.
- [x] Contas importadas produzem os mesmos códigos que seu aplicativo de origem para algoritmo, contagem de dígitos e período não padrão.
- [x] Uma importação em massa mostra uma lista de revisão; duplicatas e contas baseadas em contador são ignoradas com um aviso, e um segredo parcialmente analisado nunca é armazenado.
- [x] Segredos de autenticador são texto cifrado em repouso; um código gerado existe apenas na memória ou na área de transferência.
- [x] O desktop acessa o autenticador pela barra lateral; o celular o acessa a partir de Títulos ou do gerador.
- [x] Uma entrada de conta pode vincular e desvincular um registro de autenticador, e uma entrada vinculada expõe o código atual.
- [x] Importação, mesclagem e transferência preservam segredos de autenticador e os recriptografam sob a chave de destino.
- [x] Um segredo descriptografado nunca é mantido como uma string imutável dentro do fluxo do cofre.
- [x] A limpeza automática da área de transferência pode ser habilitada, e o histórico da área de transferência da plataforma é purgado onde o SO permite.
- [x] O build renomeado atualiza no local e mantém os dados existentes do cofre.

---

## 7. Riscos e lacunas residuais

| Risco | Status |
|------|--------|
| Um valor de método de entrada existe brevemente como texto enquanto o campo está em foco | Aceito; fora do controle do aplicativo |
| Colar ou a geração de senha cria cópias de texto breves | Aceito e documentado |
| Teclado do SO, acessibilidade e gerenciadores de área de transferência estão fora do aplicativo | Aceito |
| Buffers seguros são apagáveis, mas não off-heap | Aceito |
| Registros de autenticador ainda residiam em um único documento armazenado | Fechado pelo M3 |
| A chave do cofre ainda era legível por um processo do mesmo usuário | Fechado pelo M2 |

---

## 8. Provenance

Derivado do comportamento entregue das releases 2.2.0–2.2.7 e do histórico público de releases, incluindo o trabalho de segurança sobre entrada de segredos e tratamento da área de transferência. Identificadores de implementação são omitidos sob o modelo de divulgação no [índice](../documentation-set.md).
