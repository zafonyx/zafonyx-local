# Proteção de dados

O que o Zafonyx Local armazena, onde armazena, o que pode sair do dispositivo e quais terceiros estão envolvidos. Escrito para um encarregado de privacidade ou revisor jurídico que avalia um produto local-first, não um serviço em nuvem.

| | |
|---|---|
| **Document status** | Public |
| **Aplica-se a** | 2.0 até 2.4.1 (Shipped); itens planejados marcados |
| **Identificadores de declaração** | `DAT-nn` |
| **Ponto-chave** | Nenhum serviço armazena dados do cofre, então a maioria das perguntas de privacidade de fornecedor se resolve como "não aplicável"; a build de máquina única tem endpoints de pedido e direito que mantêm registros, nunca conteúdo do cofre — `DAT-11` |

Este documento descreve como o produto foi projetado para tratar dados. Não é uma opinião jurídica, e a ausência de uma certificação é declarada em vez de disfarçada — consulte [garantia](assurance.md).

---

## 1. A posição estrutural

**`DAT-01`** O produto não opera nenhum servidor que armazene dados de cofre, segredos ou dados de conta.
Não há sistema de contas, cofre em nuvem, sincronização em nuvem, nenhuma chave do lado do servidor, nenhum escrow, nenhuma
recuperação pelo fornecedor e nenhum backup remoto. A sincronização em rede local e o compartilhamento unidirecional movem dados apenas
entre os próprios dispositivos do usuário. A organização que fabrica o Zafonyx Local, portanto, não
detém, processa nem tem acesso ao cofre de um cliente, e não pode produzi-lo sob solicitação —
incluindo uma solicitação nossa a um cliente, ou de um cliente a nós.

Um pequeno conjunto de endpoints de serviço existe para a build de máquina única — uma definição de atualização, uma API de pedidos e pagamentos e uma verificação de direito do dispositivo. Eles mantêm registros de pedido e de direito, nunca conteúdo do cofre. Estão listados por host em [data-monitor §8](data-monitor.md#8-os-nomes-de-servidor-esperados-allow-list) e na §3 abaixo.

Três consequências decorrem disso, e elas são a resposta para grande parte de um questionário padrão de fornecedor:

1. Não há operador de dados atuando sobre o conteúdo do cofre, porque nenhum conteúdo de cofre é transmitido.
2. Não há transferência transfronteiriça de dados do cofre, porque não há transferência.
3. Não há período de retenção do lado do servidor para dados do cofre, porque não há cópia do lado do servidor. A retenção de um cofre é o que o usuário mantiver em seu próprio dispositivo. Registros de pedido e direito mantidos pelo endpoint de pagamento têm sua própria retenção — veja §5.

**`DAT-02`** A organização não é controladora nem operadora dos conteúdos do cofre. O usuário detém seus próprios dados; a chave do cofre nunca sai do dispositivo dele.

---

## 2. Inventário de dados

| Dado | Armazenado no dispositivo | Criptografado | Pode sair do dispositivo |
|------|------------------|-----------|----------------------|
| Senhas, sementes de códigos de uso único, chaves privadas de passkey, chaves privadas SSH, segredos de chave de API, chaves privadas de pares de chaves, segredos de cartão (planejados), material de recuperação criptográfica (planejado) | Sim | Sim, por registro | Apenas dentro de um contêiner selado que o usuário cria ou envia |
| Nomes de categorias, títulos de entradas, notas, nomes de usuário, alvos de host SSH, endpoints de API, chaves públicas | Sim | Metadados confidenciais, não criptografados individualmente em repouso | Apenas dentro de um contêiner selado |
| Cópia local do preenchimento automático (plataformas Apple, usada pela extensão de Autofill do sistema) | Sim | Selada sob uma chave derivada por finalidade; limitada aos campos de login necessários para oferecer e preencher | Nunca; limpa quando o cofre é bloqueado ou o preenchimento automático é desativado |
| Chave do cofre | Não — apenas em memória após presença | n/a | Nunca |
| Registro de encapsulamento | Sim | Contém apenas a chave encapsulada | Nunca |
| PIN do aplicativo | Nenhuma cópia legível | Selado por hardware quando disponível | Nunca |
| Frase secreta de backup | Não | Nunca armazenada | Nunca |
| Token de pareamento | Exibido, não armazenado | n/a | Nunca transmitido |
| Direito de compra | Builds de loja: mantido pela loja da plataforma. Build de máquina única: mantido pelo dispositivo, confirmado junto ao endpoint de direito do fornecedor | n/a | Builds de loja: apenas para a loja que o emitiu. Build de máquina única: uma consulta de direito a `app.circlecoin.me` |
| Dados de falha e diagnóstico | Ativados por padrão; o usuário pode desativar nas Configurações | Não contém dados do cofre | Sim, para o provedor de relatórios de falhas quando ativado |
| Análise de uso | **Nenhuma coletada** | n/a | n/a |

**`DAT-03`** Nenhuma análise de produto é coletada. Não há SDK de análise de produto, nenhum rastreamento de comportamento e nenhum uso de identificador de publicidade.

**`DAT-04`** O relatório de falhas é opcional, ativado por padrão e pode ser desativado nas Configurações.
Ele exclui conteúdos do cofre, senhas, chaves privadas, segredos de API, conteúdos da área de transferência, PINs,
sementes e metadados. Sua carga útil é limitada ao necessário para reproduzir uma falha.

---

## 3. Caminhos de saída

Existem sete caminhos: ações iniciadas pelo usuário (exportação de backup, transferência em LAN ou compartilhamento unidirecional), relatório de falhas ativado por padrão (desativação nas Configurações), fluxos de compra na loja exigidos pela plataforma e as próprias chamadas de serviço da build de máquina única — uma definição de atualização, uma API de pedidos e pagamentos e uma verificação de direito do dispositivo. Nada mais sai do dispositivo.

| Caminho | Gatilho | Conteúdo | Proteção |
|------|---------|---------|------------|
| Exportação de arquivo de backup | Ação do usuário | Contêiner selado inteiro | Selado sob uma chave derivada de frase secreta; nenhum metadado em texto claro; o usuário escolhe para onde vai |
| Transferência em LAN ou compartilhamento unidirecional | Ação do usuário, por sessão | Categorias selecionadas e seus registros, incluindo seus segredos | Sessão autenticada pós-quântica; entrega única; unidirecionalidade imposta pelo remetente |
| Compra na plataforma | Ação do usuário | Transação da loja, como para qualquer aplicativo pago | Tratada inteiramente pela loja da plataforma sob seus próprios termos |
| Relatório de falhas | Ativado por padrão; o usuário pode desativar | Dados de pilha e ambiente, nenhum dado do cofre | O provedor é o único terceiro que recebe qualquer coisa |
| Definição de atualização (build de máquina única) | Quando uma atualização é verificada, ou a tela de atualização é carregada | Uma consulta de versão; nenhum dado do cofre | Requisição HTTPS para `app.passwordsafevault.com`; a resposta apenas descreve a tela de atualização |
| Pedido e pagamento (build de máquina única) | Ação do usuário, quando o aplicativo é comprado | Metadados de pedido e pagamento; nenhum dado do cofre | Requisição HTTPS para `api.circlecoin.me`; o fluxo de pagamento é do próprio serviço |
| Verificação de direito (build de máquina única) | Quando o aplicativo verifica se este dispositivo pagou | Uma consulta de direito do dispositivo; nenhum dado do cofre | Requisição HTTPS para `app.circlecoin.me` |

**`DAT-05`** O PIN de bloqueio do dispositivo nunca é transmitido, nunca é usado como credencial de transferência e nunca é armazenado em forma legível. O compartilhamento usa um PIN por sessão exibido no dispositivo remetente.

**`DAT-06`** Um arquivo de backup está sob controle do usuário no momento em que é gravado. Onde ele é armazenado, quem pode lê-lo e por quanto tempo é mantido são decisões do usuário, não nossas. Uma frase secreta fraca enfraquece o contêiner independentemente do KDF.

---

## 4. Terceiros

| Parte | Papel | Dados recebidos |
|-------|------|---------------|
| Apple App Store, Google Play, Microsoft Store | Processam a compra única e a restauração | Dados de transação e direito de compra, como para qualquer aplicativo pago |
| Provedor opcional de relatórios de falhas | Recebe cargas de falhas enquanto o relatório está ativado (ativado por padrão; desativação nas Configurações) | Dados técnicos de falha, nunca dados do cofre |
| Serviço de pedido e pagamento (build de máquina única) | Processa o pedido, recebe o pagamento e registra o direito | Metadados de pedido e direito, como em qualquer compra direta; nunca dados do cofre |
| Endpoint de definição de atualização (build de máquina única) | Serve a definição da tela de atualização | A consulta de versão; nunca dados do cofre |

**`DAT-07`** Não há sistema de contas e não há login social. O cofre abre diretamente, e o Perfil é usado para informações
locais de uso e Restaurar compras, não como login do Zafonyx Local. Onde uma compra usa uma conta da loja da plataforma, essa
conta é entre o usuário e a loja da plataforma e é usada apenas para pagamento e restauração; nenhum provedor de identidade
recebe dados do produto.

**`DAT-08`** Nenhum outro terceiro está envolvido além das linhas acima. Não há fornecedor de análise, nenhuma rede de publicidade, nenhum corretor de dados e nenhum suboperador tratando conteúdo do cofre.

**`DAT-11`** O conjunto completo de nomes de servidor que o aplicativo contata está publicado em
[data-monitor §8](data-monitor.md#8-os-nomes-de-servidor-esperados-allow-list). Nenhum deles recebe
conteúdos do cofre, metadados de entradas ou a chave do cofre. Uma conexão atribuída ao processo do aplicativo
que nomeie qualquer outro servidor é inesperada e deve ser relatada por meio de
[SECURITY.md](SECURITY.md).

---

## 5. Retenção e exclusão

| Situação | O que acontece |
|-----------|--------------|
| Uso normal | Os dados permanecem no dispositivo até o usuário excluí-los |
| Exclusão de uma entrada ou registro | Esse registro é removido do armazenamento |
| Cópia do preenchimento automático | Em plataformas Apple, limpa quando o cofre é bloqueado ou o preenchimento automático é desativado; no Android, o preenchimento automático exige desbloqueio enquanto o cofre está bloqueado; removida com os dados do app |
| Redefinição explícita | O usuário é solicitado a confirmar, então o cofre e seu registro de encapsulamento são removidos |
| Desinstalação do aplicativo | Se os dados do aplicativo também são removidos depende da plataforma; trate como não garantido e redefina antes de desinstalar |
| Relatórios de falhas | Retidos pelo provedor sob sua própria política; não recebemos dados do cofre para reter |
| Dados do lado do servidor | Não existem dados do cofre. Registros de pedido e direito da build de máquina única são mantidos pelo serviço que processou o pedido |

**`DAT-09`** Não há apagamento silencioso nem exclusão automática de um cofre. Um cofre corrompido ou que não pode ser aberto produz uma explicação e uma redefinição explícita e confirmada — nunca automática. Consulte [M3 §3.5](milestones/m3-encrypted-data-store.md#35-falha-e-redefinição).

---

## 6. Direitos e solicitações

Como a organização não detém dados de cofre de clientes, o fluxo usual de acesso do titular não se aplica aos conteúdos do cofre:

- **Acesso** — o usuário já tem os dados, em seu próprio dispositivo.
- **Exclusão** — realizada localmente: exclua registros, redefina o cofre ou remova os dados do aplicativo.
- **Portabilidade** — o contêiner de backup é a exportação. É um documento selado, não um despejo em texto claro, por design.
- **Retificação** — o usuário edita seus próprios registros.
- **Oposição ao tratamento** — não há tratamento de conteúdo do cofre ao qual se opor.

**`DAT-10`** Uma solicitação que não podemos atender é uma solicitação sobre dados que não detemos. Quando uma solicitação diz respeito aos dados limitados que tratamos — um registro de compra em uma loja da plataforma, um registro de pedido no serviço de pagamento, ou um relatório de falhas enviado enquanto o relatório estava ativado — o caminho mais rápido é a loja da plataforma, o serviço de pagamento ou o próprio processo de solicitação do provedor de relatórios de falhas.

---

## 7. Postura de conformidade, declarada claramente

- **Nenhuma certificação é alegada.** Nenhum relatório SOC 2, nenhum certificado ISO/IEC 27001, nenhuma validação FIPS 140-3. Consulte [garantia](assurance.md).
- **O design minimiza dados por arquitetura**, não por política: nenhum servidor detém dados do cofre nem uma chave, então não há banco de dados do cofre a ser violado e nenhuma chave a ser intimada. Os endpoints de pedido e direito mantêm registros, nunca conteúdo do cofre.
- **As obrigações do próprio cliente** — registros de tratamento, avaliações de impacto de transferência, registros de fornecedores — geralmente são satisfeitas por "nenhum dado sai do dispositivo exceto por ação explícita do usuário", mas você deve confirmar isso em relação ao seu próprio regime em vez de confiar nesta página.
- **Não descrevemos o produto como em conformidade com uma regulamentação específica.** Qualquer declaração desse tipo pertence a um acordo assinado, não a um documento público.

---

## 8. Proveniência

Consolida os fatos de fluxo de dados publicados por marco — notadamente
[M0 §3.4](milestones/m0-foundation.md#34-conjunto-de-recursos) para a postura sem conta,
[M1 §3.3](milestones/m1-secret-safe-vault.md#33-higiene-da-área-de-transferência) para o tratamento da área de transferência,
[M2](milestones/m2-hardware-root-of-trust.md) para o PIN e a custódia de chaves em hardware,
[M4](milestones/m4-zero-trust-transfer.md) para os dois caminhos de saída,
[M7](milestones/m7-passkeys.md) para chaves privadas de passkey, e os recursos entregues nas versões 2.3.4–2.3.8
(preenchimento automático de senhas, tipos de entrada do cofre, agente SSH) — além do invariante local-first em [00-overview §3](milestones/00-overview.md#3-invariantes-transversais). Nenhum diagrama interno de fluxo de dados ou contrato de fornecedor é reproduzido.
