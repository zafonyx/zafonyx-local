# M4 — Transferência zero-trust

| | |
|---|---|
| **Release** | 2.3.0 |
| **Status** | Shipped |
| **Depende de** | M2 (chave protegida por hardware), M3 (destino de mesclagem transacional) |
| **Desbloqueia** | M5 / M6 (extensão da chave de backup), M7 (padrões de sessão) |
| **Tema** | Um contêiner de backup selado e uma sessão de transferência autenticada e pós-quântica |

---

## 1. Objetivo

- Um arquivo de backup roubado não revela senhas, metadados nem a chave do cofre.
- Backup em arquivo, compartilhamento unidirecional e transferência por LAN usam um único contêiner selado.
- Toda requisição e resposta de transferência é autenticada e criptografada; um observador passivo aprende apenas tamanhos de mensagem e temporização.
- O PIN de bloqueio do dispositivo nunca sai do dispositivo.
- Um par antigo é recusado em vez de receber um protocolo mais fraco.

O M4 consolida três caminhos anteriores — backup em arquivo, compartilhamento unidirecional e transferência por LAN — em um único design. Cada um antes rodava com sua própria maquinaria e um padrão mais baixo; os três agora compartilham o mesmo contêiner e a mesma sessão.

---

## 2. Problema

Antes da 2.3.0 os três caminhos não compartilhavam um design e não atingiam o padrão acima. Quatro lacunas motivaram a reescrita:

| Lacuna | Por que era inaceitável |
|--------|-------------------------|
| Metadados ficavam fora do texto cifrado | Qualquer pessoa com um arquivo de backup podia ler nomes de categorias e títulos de entradas |
| A chave do contêiner repousava sobre um segredo incapaz de carregar a entropia necessária | Um arquivo que sai do dispositivo deve resistir a ataque offline por quem o detém |
| O plano de controle não era totalmente selado | Um observador de LAN podia aprender mais do que tamanhos de mensagem e temporização |
| Uma credencial de dispositivo era reutilizada como credencial de transferência | Um fluxo de compartilhamento não deve pedir o PIN de bloqueio do dispositivo |

Os caminhos anteriores foram aposentados. Seus detalhes internos não são publicados, e pares antigos são recusados em vez de suportados.

---

## 3. Design

### 3.1 Contêiner de backup selado

Um único formato de contêiner atende backup em arquivo e transferência por LAN.

Um contêiner é um cabeçalho versionado seguido de um texto cifrado autenticado sobre o documento inteiro. O cabeçalho carrega apenas o que um leitor precisa para abrir o corpo — a versão do formato, os parâmetros de derivação de chave e a chave de conteúdo encapsulada — e nada sobre o conteúdo. A ordem dos campos e a codificação são detalhes de implementação.

Conteúdo do documento:

- Contas: nomes de categorias, títulos de entradas, descrições, carimbos de data/hora e referências de autenticador.
- Registros de autenticador: rótulo, emissor e segredo.
- Listas opcionais de registros adicionadas por marcos posteriores.

Todo segredo dentro do documento é adicionalmente selado sob uma **chave de conteúdo** aleatória por backup, de modo que o texto cifrado por registro mantém sua forma existente em vez de aparecer como texto claro no documento. A chave de conteúdo é aleatória, usada uma única vez e apagada após o uso.

**Hierarquia de chaves**

```
passphrase  --memory-hard KDF-->  wrapping key
                                   │
                                   ▼
                            unwrap content key  ──►  decrypt document
```

- A chave de encapsulamento nunca sai da memória e nunca é gravada em lugar algum.
- A frase secreta de um backup em arquivo é escolhida pelo usuário e imposta a um comprimento mínimo; não há caminho de recuperação.
- Para transferência por LAN, o material da frase secreta é o token de pareamento mais o PIN da sessão, de modo que um conteúdo capturado não pode ser aberto apenas com o PIN.
- O cabeçalho é totalmente autenticado: alterar qualquer campo do cabeçalho invalida o texto cifrado.
- Os parâmetros de KDF declarados têm seus limites verificados **antes** de o KDF rodar, de modo que um arquivo forjado não pode esgotar a memória na importação.
- A cifra não consegue distinguir uma frase secreta errada de um arquivo corrompido, então ambos aparecem como uma única mensagem.
- Formatos de contêiner anteriores são recusados em vez de mantidos como compatibilidade somente leitura: eles não atingiam este padrão, e manter um leitor manteria o design mais fraco alcançável.

### 3.2 Disciplina de buffers

- Um segredo passa do texto cifrado armazenado para um buffer apagável, é re-selado diretamente a partir desse buffer e é limpo imediatamente.
- Nenhuma senha em texto claro é convertida em texto imutável durante backup ou restauração.
- O construtor de backup toma emprestada a chave de conteúdo; o código que abriu o contêiner é dono dela e a limpa.
- Os únicos valores de texto no fluxo são texto cifrado e metadados, que não precisam de limpeza.

### 3.3 Compartilhamento unidirecional

- O remetente escolhe categorias e recebe um código de pareamento com prazo limitado mais um PIN de sessão recém-gerado.
- O PIN é exibido na tela do remetente, não codificado no código de pareamento.
- O destinatário prova o PIN, busca o contêiner, mescla localmente e nunca envia dados de volta.
- O conteúdo carrega apenas as categorias selecionadas e apenas os registros de autenticador vinculados a entradas dentro delas.
- A garantia unidirecional é imposta pelo remetente: o caminho de escrita é recusado durante toda a sessão de compartilhamento, de modo que um destinatário que ignore a dica de roteamento ainda assim não consegue escrever no cofre do remetente.
- A entrega é única: a primeira busca bem-sucedida serve o conteúdo e para de anunciar. Servir repetidamente durante toda a janela manteria um conteúdo decifrável alcançável.
- Tentativas repetidas de PIN errado fecham a janela; a contagem regressiva do remetente termina e um novo código é necessário.
- O PIN de bloqueio do dispositivo nunca é usado nem comparado.

### 3.4 Sessão de transferência autenticada

Ambos os modos de transferência usam o mesmo estabelecimento de sessão.

**Papéis:** o host anuncia um código de pareamento; o dispositivo que escaneia o lê. Ambos os modos de transferência usam o mesmo estabelecimento de sessão.

**Fluxo, em nível de design:** o host oferece uma chave pública pós-quântica efêmera. O dispositivo que escaneia prova conhecimento do token de pareamento e do PIN da sessão em uma única troca de mensagens, depois encapsula um segredo compartilhado para o host. O host valida a requisição antes de decapsular, e cada direção da sessão deriva sua própria chave. Todo corpo de requisição e resposta posterior é selado sob sua chave de direção.

**Propriedades de segurança:**

- O token é dado aleatório de alta entropia. Ele nunca é transmitido e autentica o pareamento em vez de criptografar com um valor que poderia ser adivinhado offline.
- O PIN tem baixa entropia e nunca contribui para as chaves de sessão. A sessão, portanto, mantém toda a força da troca de chaves, e não há nada para um atacante offline testar.
- O material da troca de chaves é efêmero e usado uma única vez; uma repetição é recusada.
- Uma sessão é de curta duração e é encerrada junto com suas chaves.
- Toda rejeição parece igual ao par, de modo que um atacante não consegue distinguir um token errado de um PIN errado, e um estranho não consegue fazer o dispositivo receptor exibir um diálogo.
- O dispositivo receptor recusa uma sessão a menos que sua própria credencial de bloqueio esteja configurada.

**Sem downgrade:** o código de pareamento carrega uma versão de protocolo explícita. Um par que não a anuncia é recusado antes da discagem, e o remetente recusa o endpoint aposentado. Deliberadamente não há fallback.

### 3.5 Interface do usuário

- A transferência oferece dois modos, sincronização e compartilhamento, atrás do gate pago.
- Ambos mostram o PIN de sessão gerado sob o código de pareamento.
- Um código de pareamento deixa de ser anunciado assim que a sessão é estabelecida, quando o usuário sai da
  página, ou quando o modo é trocado.
- O compartilhamento exige pelo menos uma categoria selecionada e mostra uma contagem regressiva enquanto anuncia.
- O resultado relata o que a transferência carregou, nunca o tamanho do cofre local.
- Uma ação de escaneamento de sincronização também aceita um código de compartilhamento e segue o caminho somente recebimento.

---

## 4. Decisões e alternativas rejeitadas

| Decisão | Por quê |
|---------|---------|
| Um contêiner para backup em arquivo e transferência | Uma implementação em vez de duas; um formato para auditar |
| KDF com uso intensivo de memória sobre uma frase secreta do usuário para arquivos | Um segredo numérico não consegue carregar a entropia que um arquivo resistente a offline precisa |
| Token mais PIN de sessão para transferência | Nenhuma frase secreta digitada pelo usuário; o token carrega a entropia |
| Chave de conteúdo aleatória por backup | Mantém a forma do texto cifrado por registro e desencapsula uma única vez |
| ML-KEM-768 | Pós-quântico, e disponível na biblioteca de toda plataforma-alvo |
| PIN provado durante o pareamento, nunca usado como material de chave | Um PIN de baixa entropia não deve enfraquecer a sessão |
| PIN por sessão exibido no dispositivo remetente | Substitui o PIN de bloqueio reutilizável do dispositivo; a autorização passa a ser "consegue ver a tela do remetente" |
| Pareamento único e entrega única | Limita a janela de exposição de um código fotografado |
| Caminho de escrita recusado durante toda a sessão de compartilhamento | Impõe o unidirecional no remetente, não pelo comportamento do destinatário |
| Sem caminho de downgrade | Um fallback mais fraco permitiria a um atacante forçar a troca aposentada |
| Formatos de contêiner aposentados recusados | Eles não atingiam o padrão de confidencialidade; um leitor manteria esse caminho vivo |

Rejeitado: derivar a chave do contêiner a partir das chaves de sessão de transferência. Isso removeria o custo do KDF, mas exige seu próprio design de contêiner.

---

## 5. Componentes

| Responsabilidade | Papel |
|------------------|-------|
| Serviço de contêiner | Selar, abrir, validar parâmetros declarados, autenticar o cabeçalho |
| Construtor de conteúdo | Re-selar segredos de registro da chave do cofre para a chave de conteúdo e de volta |
| Diálogos de frase secreta | Entrada de backup e restauração, com confirmação na exportação |
| Serviço de transferência | Anúncio, tempo de vida da sessão, imposição do unidirecional |
| Camada de sessão | Troca de chaves efêmera, prova de pareamento, selagem por direção |
| Serviço de mesclagem | Abrir o contêiner, recriptografar no cofre local, relatar um resumo |
| UI de transferência | Segmentos de sincronização e compartilhamento, escaneamento, estados de progresso e resultado |

---

## 6. Security properties

**Contêiner**

- [x] Um contêiner selado em um dispositivo abre em outro com a mesma frase secreta, e somente com a frase secreta correta.
- [x] O cabeçalho não carrega metadados de conteúdo: nomes de categorias e títulos não aparecem em lugar algum fora do texto cifrado.
- [x] Segredos de registro dentro do documento permanecem texto cifrado, não texto claro.
- [x] Qualquer modificação no texto cifrado ou no cabeçalho é detectada e rejeitada.
- [x] Os parâmetros de custo declarados têm seus limites verificados antes de qualquer trabalho caro começar, de modo que um arquivo forjado não pode esgotar a memória.
- [x] Formatos aposentados e entrada malformada são recusados em vez de lidos pela metade.

**Restauração e transferência**

- [x] Um conteúdo de transferência abre somente com o token de pareamento e o PIN da sessão.
- [x] Um token errado e um PIN errado produzem a mesma falha observável.
- [x] Nomes de categorias, títulos e segredos não aparecem em nenhum corpo de requisição ou resposta.
- [x] Segredos restaurados são recriptografados sob a chave do dispositivo de destino.
- [x] Um par que não anuncia a versão atual do protocolo é recusado antes de conectar.
- [x] O endpoint aposentado é recusado.

**Compartilhamento**

- [x] O PIN da sessão é gerado por compartilhamento e o PIN de bloqueio do dispositivo não é aceito.
- [x] PINs errados repetidos fecham a janela.
- [x] Um destinatário não consegue escrever no cofre do remetente, mesmo que ignore o sinal unidirecional.
- [x] O conteúdo contém exatamente as categorias selecionadas e os registros de autenticador vinculados a elas.
- [x] A entrega é única; o conteúdo não é oferecido novamente após uma busca bem-sucedida.

---

## 7. Riscos e lacunas residuais

| Risco | Status |
|-------|--------|
| Um host na mesma rede pode ocupar uma janela de pareamento com requisições falsas | Incômodo de disponibilidade aceito; sem impacto na confidencialidade |
| A entropia da frase secreta é o limite real para backups em arquivo | Apenas um comprimento mínimo é imposto; não há medidor de força |
| Sem recuperação para uma frase secreta de backup perdida | Por design; declarado no diálogo |
| Texto claro existe brevemente na memória durante o backup | Inevitável com criptografia por registro; um registro por vez, buffer apagado |
| Um contêiner significa um raio de impacto | Aceito; as propriedades de adulteração e ida e volta acima são a proteção |
| Custo do KDF com uso intensivo de memória em celulares antigos | Os parâmetros viajam com o contêiner e foram dimensionados para hardware intermediário mais antigo |
| Compartilhamento e sincronização compartilham um design de sessão | Aceito; um defeito afeta ambos, e é por isso que as propriedades acima cobrem ambos |

---

## 8. Provenance

Derivado do comportamento entregue da versão 2.3.0 e do histórico público de releases. Layouts de transmissão, nomes de campos, caminhos de endpoint, strings de dados associados, códigos de status e localizações no código-fonte são omitidos sob o modelo de divulgação no [índice](../documentation-set.md).
