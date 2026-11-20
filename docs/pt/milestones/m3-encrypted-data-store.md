# M3 — Armazenamento de dados criptografado

| | |
|---|---|
| **Versão** | 2.2.8 |
| **Status** | Shipped |
| **Depende de** | M0, M1 |
| **Desbloqueia** | M4 (destino de mesclagem transacional), M5 / M6 (armazenamentos por registro) |
| **Tema** | Substituir um cofre de documento único por um armazenamento relacional criptografado e uma migração verificada |

---

## 1. Objetivo

Migrar o cofre de dois documentos criptografados para um único armazenamento criptografado, com gravações por registro e uma migração única verificada. Após a migração, o armazenamento é a única fonte de verdade e os documentos antigos são removidos.

O formato dos segredos não muda: senhas e segredos de autenticador continuam sendo texto cifrado autenticado sob a chave do cofre. Apenas o contêiner muda.

---

## 2. Problema

Contas e itens de autenticador eram mantidos, cada um, como um único documento armazenado.

| Problema | Consequência |
|---------|-------------|
| Cada salvamento reescrevia o cofre inteiro | Qualquer gravação parcial colocava todo o cofre em risco |
| Sem transações | Uma edição com falha podia deixar entradas e vínculos inconsistentes |
| Dois documentos independentes | Os vínculos entre contas, entradas e autenticadores podiam divergir |
| Sem consulta por registro | Carregamento e busca materializavam tudo |
| Sem restrições | Títulos duplicados e vínculos órfãos eram impedidos apenas no código da aplicação |

O armazenamento também precisa de uma chave própria, derivada exclusivamente para essa finalidade, para que a chave do banco de dados não seja a chave do cofre.

---

## 3. Design

### 3.1 Banco de dados e chaves

- Um único arquivo de banco de dados criptografado por dispositivo.
- Uma build que não consegue confirmar que a camada de criptografia está ativa se recusa a abrir o armazenamento em vez de
  gravar um cofre não criptografado.
- A chave do banco de dados **não** é a chave do cofre. Ela é derivada da chave do cofre exclusivamente para essa finalidade, de modo que uma chave derivada não expõe a outra.
- A derivação ocorre dentro da camada de chaves da plataforma sempre que um chip de segurança está disponível, para que a chave do cofre não entre no runtime da aplicação para essa finalidade. No Linux, quando for lançado, ela ocorre em processo.

### 3.2 Modelo de dados

Um conjunto de registros por tipo de registro, além de metadados de versão do esquema que também registram se a
migração foi concluída.

Propriedades principais:

- Categorias, entradas e itens de autenticador são armazenados como registros separados em vez de um único documento, de modo que uma gravação toca apenas o que mudou.
- Uma categoria tem um identificador estável, de modo que reordenar ou renomear a árvore não redireciona as entradas sob ela.
- Os títulos das entradas são únicos dentro de uma categoria, garantido pelo armazenamento em vez do código da aplicação.
- Um registro de autenticador se refere a no máximo uma entrada, de modo que renomear uma categoria ou mover uma entrada não exige gravação adicional.
- Excluir uma entrada desvincula seu registro de autenticador em vez de excluí-lo.
- A integridade referencial é garantida pelo armazenamento: nenhum registro órfão e nenhum título duplicado a partir de qualquer caminho de código.

Definições de colunas, definições de índices e codificação de identificadores são omitidas sob o modelo de divulgação.

### 3.3 Camada de acesso

- Todas as leituras e gravações passam por uma única camada de acesso; nenhuma tela ou caminho de importação toca o motor de armazenamento diretamente.
- A camada expõe operações de categoria, entrada e autenticador e mantém as invariantes de registro acima.
- Após a migração, não há fallback de leitura ou gravação para o formato anterior à 2.2.8.

### 3.4 Migração

A migração a partir do formato anterior à 2.2.8 é uma operação **verificada, reversível e única**. Ela é executada quando o armazenamento é aberto e segue três regras:

1. **Importar em uma única transação.** Uma importação parcial é impossível.
2. **Verificar antes de confiar.** O conteúdo importado é lido de volta e comparado com a origem. Apenas uma correspondência total conta como sucesso.
3. **Reter a origem até o sucesso.** Se a verificação falhar, a importação é descartada e o formato anterior é mantido como fonte de verdade, de modo que a próxima abertura tenta novamente em vez de perder dados.

O formato anterior é excluído apenas após uma verificação bem-sucedida. Uma migração que não consegue ser concluída deixa o aplicativo no formato antigo e relata a condição em vez de degradar silenciosamente.

As etapas de verificação, os identificadores e as garantias de ordenação são detalhes de implementação e são omitidos.

### 3.5 Falha e redefinição

- Se o armazenamento ou sua chave não puderem ser abertos, a tela de bloqueio explica o motivo e oferece uma redefinição explícita e confirmada em vez de deixar o aplicativo inutilizável.
- A redefinição é iniciada pelo usuário. Não há apagamento silencioso, e ela nunca é executada automaticamente.
- Um armazenamento corrompido nunca faz o aplicativo criar uma chave substituta sobre dados existentes.

---

## 4. Decisões e alternativas rejeitadas

| Decisão | Por quê |
|----------|-----|
| Registros normalizados, não um único documento armazenado | Gravações por registro, restrições garantidas pelo armazenamento, atualizações de vínculos transacionais |
| Identificadores de categoria estáveis | Renomeações e reordenações não redirecionam entradas |
| Unicidade de título garantida pelo armazenamento | A regra do produto torna-se impossível de violar a partir de qualquer caminho de código |
| Vínculo um-para-um de autenticador | Renomeações e movimentações não exigem gravação adicional |
| Derivação de chave por finalidade | A chave do banco de dados não é a chave do cofre |
| Derivação dentro da camada de chaves onde existe um chip | Mantém a chave do cofre fora do runtime da aplicação |
| Importação verificada, depois expurgo | O formato antigo permanece autoritativo até que o novo armazenamento seja comprovadamente correto |
| Diálogo de redefinição explícito | Um armazenamento corrompido não deve inutilizar o aplicativo silenciosamente |

Rejeitados: manter os documentos antigos como fallback de leitura após a migração (duas fontes de verdade) e migrar campos legados de autenticador embutidos (o armazenamento separado já é responsável por eles).

---

## 5. Componentes

| Responsabilidade | Papel |
|---------------|------|
| Serviço de armazenamento | Abertura, tratamento de chaves, versionamento de esquema, estado de migração, sinalização de redefinição |
| Derivação de chave | Derivação específica por finalidade a partir da chave do cofre |
| Camada de acesso | Operações de categoria, entrada e autenticador com invariantes de registro |
| Diálogo de redefinição | Explica um cofre que não pode ser aberto e confirma uma redefinição |
| UI de contas | Lê e grava através da camada de acesso |

---

## 6. Security properties

- [x] Uma primeira inicialização no formato anterior à 2.2.8 transporta cada categoria, entrada e registro de autenticador para o armazenamento criptografado.
- [x] O conteúdo do novo armazenamento corresponde à origem em contagem de registros, títulos, texto cifrado, vínculos e ordem.
- [x] O formato anterior é removido apenas após uma verificação bem-sucedida.
- [x] Uma verificação com falha deixa o formato anterior autoritativo, e nenhum dado é perdido.
- [x] Um armazenamento de registros que não está criptografado não pode ser aberto; o aplicativo nunca grava um cofre não criptografado.
- [x] A chave do banco de dados difere da chave do cofre.
- [x] Títulos duplicados dentro de uma categoria são rejeitados independentemente de qual caminho de código tente criá-los.
- [x] Renomear ou mover não quebra um vínculo de autenticador.
- [x] Um armazenamento ilegível produz uma explicação e uma redefinição explícita, nunca um apagamento silencioso.

---

## 7. Riscos e itens em aberto

| Risco | Mitigação |
|------|------------|
| Um bug de migração perde dados do cofre | Uma transação, verificação completa, rollback, origem retida em qualquer falha |
| Títulos duplicados no formato antigo dentro de uma categoria | O mais recente prevalece; a colisão é exposta em vez de resolvida silenciosamente |
| A camada de criptografia está ausente ou foi substituída em uma build | O armazenamento se recusa a abrir em vez de gravar texto simples |
| Uma mudança na chave do banco de dados tornaria o cofre órfão | A chave deriva da chave do cofre, então muda apenas quando a chave do cofre muda |
| O Linux (planejado) deriva a chave do banco de dados em processo | Aceito para a plataforma planejada; mesma saída, chave do cofre brevemente em memória |
| Evolução futura do esquema | Armazenamento versionado; atualizações devem ser aditivas e transacionais |

---

## 8. Provenance

Derivado do comportamento entregue na versão 2.2.8 e do histórico público de versões. Definições de esquema, chaves de armazenamento e código de migração são omitidos sob o modelo de divulgação no [índice](../documentation-set.md).
