# M5 — Carteira: cartões bancários

| | |
|---|---|
| **Release** | 2.4.0 |
| **Status** | Planned — design concluído, implementação não iniciada |
| **Depende de** | M3 (armazenamento por registro), M4 (padrão de chave de backup) |
| **Desbloqueia** | M6 (registros de cripto na mesma página) |
| **Tema** | Dividir o cofre por tipo de registro em vez de adicionar "tipos" às contas |

---

## 1. Objetivo

Dar aos cartões bancários sua própria seção, tipo de registro, armazenamento e chave de backup, mantendo o armazenamento de contas apenas para contas. Substituir os destinos separados de gerador de senhas e segurança por uma única página **Securities**.

Um cartão não é uma conta. Ele tem número, titular, validade, código de segurança e PIN; colocar esses dados em uma linha de conta faz com que carregamento de contas, busca, pontuação de segurança e mesclagem tratem não-senhas como senhas.

---

## 2. Problema

O cofre é um único mapa de categorias de entradas de login. Adicionar cartões forçaria um campo "tipo" e colunas de cartão em cada entrada de conta. Três abordagens foram consideradas:

| Abordagem | Veredito |
|----------|---------|
| **A — tipos dentro do armazenamento de contas** | Rejeitar. Carregamento de contas, busca, pontuação de segurança, contagem de perfil e mesclagem tornam-se cientes do tipo; números de cartão ficam ao lado de senhas |
| **B — uma lista de carteira compartilhada com um campo de tipo** | Rejeitar. Dois esquemas compartilham uma lista; uma falha de descriptografia de cartão e uma falha de descriptografia de cripto falham como uma só importação; cada versão deve tolerar linhas que não consegue editar |
| **C — um armazenamento por tipo de registro** | Escolher. Contas, itens do autenticador, cartões e registros de cripto mantêm cada um um esquema e uma chave de backup |

C segue o padrão que o armazenamento do autenticador já estabeleceu, portanto é a extensão de menor risco.

---

## 3. Design

### 3.1 Navegação e arquitetura da informação

Destinos em ordem:

1. **Account** — a página atual do cofre, apenas contas. O rótulo muda de Vault para Account. Categorias, edição em linha, vínculo com autenticador e busca comportam-se como hoje.
2. **Wallet** — nova página. A 2.4.0 mostra cartões bancários.
3. **Securities** — gerador de senhas e saúde de segurança da conta em uma única página. Generator e Security são removidos como destinos.
4. **Authenticator** — o desktop mantém o item na barra lateral; o mobile o abre a partir de Securities.
5. **Transfer**, **Settings** — inalterados.
6. **Profile** — informações da conta e de uso.

Navegação inferior no mobile: Account, Wallet, Securities, Transfer, Settings.

- O autenticador permanece em seu próprio armazenamento e não é mesclado em Securities.

### 3.2 Armazenamento de contas inalterado

O armazenamento de contas permanece um mapa de categorias de entradas de login: um título, a senha como texto cifrado, uma
descrição opcional, um horário de última atualização e uma referência opcional ao autenticador.

Sem campo de tipo. Sem número de cartão, código de segurança, PIN, chave privada ou palavras de recuperação em uma conta. Logins de serviços de pagamento permanecem contas.

A saúde de segurança e a contagem de senhas do perfil continuam lendo apenas o armazenamento de contas. Um cartão não deve alterar a pontuação nem o total de senhas.

Um identificador estável de conta permanece fora do escopo desta versão.

### 3.3 Registros de cartão bancário

Cartões ficam em sua própria lista plana — sem categorias.

Um registro de cartão contém seu próprio identificador, um rótulo de exibição, um nome de titular opcional, a bandeira, o
número do cartão, os quatro últimos dígitos para exibição, uma validade opcional, um código de segurança opcional, um
PIN de cartão opcional, notas opcionais e um horário de última atualização.

O **número do cartão, o código de segurança e o PIN do cartão são texto cifrado**. O identificador, o rótulo, o nome do
titular, a bandeira, os quatro últimos dígitos, a validade, as notas e os carimbos de data/hora são metadados confidenciais. O valor
armazenado dos quatro últimos dígitos é derivado ao salvar e nunca contém o número completo.

Validação:

- Número do cartão: apenas dígitos, com limite de comprimento. Uma falha de checksum é um aviso, não um bloqueio.
- Código de segurança e PIN do cartão, quando presentes: cadeias curtas de dígitos, com limite de comprimento.
- O valor armazenado dos quatro últimos dígitos é recalculado sempre que o número é salvo ou recifrado. Um valor restaurado que não corresponde ao número descriptografado não é confiável.

A linha da lista mostra rótulo, bandeira, número mascarado e validade. O número completo, o código de segurança e o PIN permanecem mascarados até serem revelados. A cópia passa pelo serviço de área de transferência: número como ação principal, código de segurança apenas quando existir.

Sem vínculo com autenticador em um cartão. Sem leitura de cartão, consulta de emissor ou tokenização de rede. Rótulo sugerido quando vazio: bandeira mais os quatro últimos dígitos.

### 3.4 Criptografia

Reutilizar a chave do cofre e o mesmo serviço de criptografia autenticada usado para senhas e segredos do autenticador:

- Cartão: número, código de segurança, PIN.
- Conta: apenas a senha, inalterado.

Regras:

- A chave do cofre permanece na camada de chave de hardware ou do SO.
- Descriptografar apenas para revelar, editar, copiar ou recifrar na restauração.
- Limpar os bytes descriptografados após o uso.
- Nunca registrar em log um número de cartão, código de segurança ou PIN.
- Na restauração, descriptografar cada segredo presente com a chave do contêiner e recifrá-lo com a chave local. Um segredo com falha faz falhar aquela lista; nunca gravar uma lista de cartões parcial.
- No carregamento, não substituir um segredo com falha por um valor vazio; deixá-lo e exibi-lo como ilegível.
- Segredos opcionais vazios são omitidos, não armazenados como texto cifrado vazio.

### 3.5 Backup e transferência

- O payload de backup mantém o documento de contas e a lista do autenticador, e pode adicionar uma lista de cartões.
- Uma lista de cartões vazia é omitida.
- Ordem de restauração: contas, depois itens do autenticador, depois cartões.
- A mesclagem corresponde apenas por identificador: o mesmo identificador mantém o horário de atualização mais recente; um identificador desconhecido é anexado; cartões nunca são correspondidos por rótulo; campos desconhecidos em um cartão são preservados.
- Uma versão mais antiga que importa um arquivo mais novo mescla contas e itens do autenticador e ignora a lista de cartões. Cartões sincronizam apenas entre versões que os conhecem, portanto os usuários são aconselhados a atualizar todos os dispositivos pareados antes de confiar em itens da Wallet.
- Uma lista de registros desconhecida nunca é absorvida nos dados de contas.

### 3.6 Página Wallet

Seguir a página do autenticador, não a linha de conta em linha:

- Título do cabeçalho Wallet.
- Add abre um editor de cartão em branco.
- Lista, detalhe e editor para um registro.
- A busca filtra rótulo, nome do titular, bandeira, quatro últimos dígitos e validade; ela **não** descriptografa o número.
- Delete remove apenas o cartão; não toca em contas nem em registros do autenticador.

### 3.7 Página Securities

Um destino, dois blocos em uma rolagem (ou dois segmentos se um telefone for curto demais):

1. **Generator** — o gerador de senhas atual; manter o vínculo com o autenticador no mobile.
2. **Security** — o relatório de saúde atual (pontuação, fracas, reutilizadas, antigas); ainda lê apenas o armazenamento de contas; aprofundar em um problema abre aquela entrada de conta.

Generator e Security não existem mais como destinos; ambos aparecem apenas dentro de Securities. O
autenticador mantém sua própria rota, portanto nenhuma página mostra um dos dois sem o outro.

A busca rápida de contas permanece apenas para contas. Cartões são copiados a partir da Wallet.

---

## 4. Decisões e alternativas rejeitadas

| Decisão | Por quê |
|----------|-----|
| Armazenamento de cartões separado | Um esquema, um domínio de falha, mesclagem e chave de backup independentes |
| Armazenamento de contas permanece apenas para contas | Pontuação de segurança, busca e mesclagem mantêm seu significado existente |
| Exibição mascarada, revelação sob demanda | Uma lista de cartões na tela é o principal risco de olhadinha por cima do ombro |
| Apenas os quatro últimos dígitos na lista | Suficiente para reconhecer um cartão sem expor o número |
| Falha de checksum é um aviso | Um número válido mas incomum não deve ser impossível de salvar |
| Preservar campos desconhecidos em um registro | Um campo de um cliente mais novo não deve ser removido por uma gravação mais antiga |

Rejeitados: um campo de tipo em contas, uma lista de carteira compartilhada, armazenar um número de cartão em texto claro e leitura de cartão ou tokenização de rede nesta versão.

---

## 5. Componentes

| Responsabilidade | Papel |
|---------------|------|
| Registros de cartão | Campos, validação, derivação dos quatro últimos dígitos, preservação de campos desconhecidos |
| Armazenamento de cartões | Carregar, salvar, exportar, recriptografia na restauração, mesclagem por identificador |
| Integração de backup | Lista de cartões opcional no payload, ordenação de restauração |
| Navegação do app | Destinos Account / Wallet / Securities e mapeamento de índice |
| UI da Wallet | Lista, detalhe, editor, revelar e copiar |
| UI de Securities | Hospeda o gerador e o relatório de segurança |
| Localização | Novas strings em todos os idiomas suportados |

---

## 6. Security properties

- [ ] O destino de contas é rotulado Account e edita apenas registros de conta.
- [ ] Generator e Security são um único destino Securities; o autenticador ainda é acessível.
- [ ] Cartões ficam em seu próprio conjunto de registros, não no armazenamento de contas.
- [ ] Número, código de segurança e PIN são texto cifrado; as listas mostram apenas os quatro últimos dígitos.
- [ ] Backup e transferência carregam a lista de cartões e recifram os segredos dos cartões.
- [ ] O comportamento de mesclagem de contas permanece inalterado; a pontuação de segurança e a contagem de senhas ignoram cartões.
- [ ] Uma versão anterior à Wallet ainda consegue importar contas e itens do autenticador de um arquivo que também contém cartões.
- [ ] Excluir um cartão não toca em contas nem em registros do autenticador.
- [ ] A busca nunca descriptografa um número de cartão.
- [ ] Uma versão mais antiga ignora a lista de cartões sem reescrevê-la.

---

## 7. Riscos e itens em aberto

| Risco | Mitigação |
|------|------------|
| Metadados do cartão (rótulo, titular, quatro últimos dígitos, validade) estão em texto claro em repouso | Aceito, mesmo modelo dos títulos de entrada; os segredos são cifrados |
| Uma falha de restauração poderia descartar campos futuros desconhecidos | Preservar campos desconhecidos; nunca reconstruir a lista a partir de um modelo parcial |
| Clientes mais antigos ignoram silenciosamente a lista de cartões | Nota de versão: atualizar todos os dispositivos pareados antes de confiar na Wallet |
| Reutilização de índice de navegação após remover Generator / Security | Mapear ou redefinir o índice armazenado |
| Ainda não há identificador estável de conta | Cartões usam seu próprio identificador e não dependem da identidade da conta |

---

## 8. Provenance

Resume o escopo da 2.4.0 conforme planejado. Chaves de armazenamento, localizações de código-fonte e identificadores internos são omitidos sob o modelo de divulgação no [índice](../documentation-set.md).
