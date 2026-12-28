# Glossário

Cada termo usado nestes documentos, definido uma vez, com o local onde é explicado em detalhe.

| | |
|---|---|
| **Document status** | Public |
| **Aplica-se a** | Todos os documentos deste repositório |

---

## Chaves e criptografia

**Chave do cofre** — A única chave simétrica de 32 bytes que protege o conteúdo do cofre. Nunca
sai do dispositivo e nunca é armazenada desembrulhada. [Cryptography §1](cryptography.md#1-hierarquia-de-chaves)

**Chave de embrulho** — Uma chave mantida dentro de um chip de segurança do dispositivo ou do
keystore do sistema operacional que não pode ser exportada. Ela criptografa (embrulha) a chave do
cofre, de modo que a chave do cofre não precise repousar em forma legível.
[M2](milestones/m2-hardware-root-of-trust.md)

**Registro de embrulho** — A única cópia durável da chave do cofre: a chave embrulhada, mais qual
nível de custódia a produziu. Inútil sem a chave de embrulho.

**Hardware-sealed** — Embrulhada por uma chave que não pode sair de um chip de segurança, liberada
apenas após a presença do usuário. Aplica-se somente a Windows, macOS, iOS e Android. Linux está
planejado; web não é suportado. [Cryptography §3](cryptography.md#3-níveis-de-custódia-de-chaves)

**Sealed** — Criptografado com autenticação sob uma chave que apenas a parte pretendida pode
derivar. Usado para segredos e contêineres, não para descrever um dispositivo.

**Chave de conteúdo** — Uma chave aleatória, usada uma vez por contêiner de backup, que embrulha o
texto cifrado de cada registro dentro do documento. Apagada após o uso.

**Chave do banco de dados** — Uma chave derivada da chave do cofre exclusivamente para abrir o
armazenamento relacional criptografado. Não é a chave do cofre.
[M3 §3.1](milestones/m3-encrypted-data-store.md#35-falha-e-redefinição)

**Chave derivada por finalidade** — Qualquer chave derivada da chave do cofre para exatamente um
uso, de modo que sua exposição não exponha a chave do cofre.

**Sessão protegida** — A sessão nativa, disponível em plataformas com suporte de chip, que mantém
a chave do cofre liberada e realiza operações, de modo que nenhuma chave em texto claro de longa
duração permaneça no aplicativo.

**KDF (função de derivação de chave)** — Uma função deliberadamente lenta que transforma uma
frase-senha em uma chave. Este produto usa uma com uso intensivo de memória para backups.
[Cryptography §2](cryptography.md#2-primitivas)

**Nonce** — Um valor aleatório usado uma vez por criptografia. A reutilização sob a mesma chave é
catastrófica para criptografia autenticada, portanto cada criptografia recebe um novo.

**Criptografia autenticada** — Criptografia que também detecta adulteração, de modo que um texto
cifrado modificado é rejeitado em vez de descriptografado como lixo.

**CSPRNG** — O gerador aleatório criptograficamente seguro do sistema operacional; a única fonte
de material de chave, nonces, tokens e PINs de sessão aqui.

---

## Custódia e acesso

**Nível de custódia** — O nível de capacidade classificado que um dispositivo alcança para manter
a chave do cofre, desde um portão de presença com suporte de chip até um embrulho por PIN do
aplicativo. Um dispositivo usa o nível mais alto que consegue satisfazer.
[Cryptography §3](cryptography.md#3-níveis-de-custódia-de-chaves)

**Presença do usuário** — Prova de que um humano está no dispositivo: uma biometria, uma
credencial do dispositivo ou um PIN verificado dentro de um chip. Necessária para liberar a chave
do cofre; um processo em segundo plano não pode fornecê-la.
[Cryptography §1](cryptography.md#1-hierarquia-de-chaves)

**PIN do aplicativo** — Uma credencial do dispositivo usada para desbloquear o aplicativo. Nunca
transmitida, nunca usada como credencial de transferência, nunca armazenada em forma legível.

**Credencial do dispositivo** — Uma biometria ou credencial de bloqueio pertencente ao sistema
operacional, distinta do PIN do aplicativo.

---

## Registros e armazenamento

**Tipo de registro** — Uma classe de item armazenado com seu próprio armazenamento e sua própria
chave de backup: entradas de login, itens de autenticador, passkeys, cartões bancários (planejados), registros de cripto
(planejados). Os tipos de registro nunca compartilham uma lista.
[M5 §3.1](milestones/m5-wallet-bank-cards.md#31-navegação-e-arquitetura-da-informação)

**Tipo de entrada do cofre** — Um dos tipos de entrada armazenados no cofre: login, chave SSH, chave de API ou
par de chaves públicas/privadas. Cada tipo tem seu próprio conjunto de campos e limite de tamanho de segredo; apenas entradas de login
são oferecidas pelo preenchimento automático de senhas e pela busca rápida. Um tipo desconhecido de uma build mais nova é preservado
e nunca tratado como login.

**Agente SSH** — O recurso opcional do macOS e do Windows que assina desafios SSH com chaves privadas SSH
armazenadas no cofre. Cada solicitação pede aprovação; alvos de host opcionais limitam quais servidores
recebem uma chave; a chave é usada apenas para assinar e limpa da memória de trabalho depois. O iOS e o
Android armazenam entradas de chave SSH mas não executam o agente.

**Preenchimento automático de senhas** — O recurso da plataforma que oferece nomes de usuário e senhas de login salvos a
apps e navegadores através do provedor de preenchimento automático do sistema, sem a área de transferência. Disponível na Apple
(Safari e apps que usam o preenchimento automático do sistema) e no Android (Chrome testado e apps vinculados). Apenas entradas de login
com um site correspondente, ou um app Android vinculado, são oferecidas; o preenchimento automático de códigos de verificação não está incluído. No
Windows, as entradas armazenam o nome de usuário e hosts simples para uma extensão de navegador que ainda não foi lançada; a digitação automática
dentro do app está disponível em vez disso.

**Cópia do Autofill** — Em plataformas Apple, a cópia selada no dispositivo dos campos de login que a extensão de
Autofill do sistema lê após presença do usuário. Limpa quando o cofre é bloqueado ou o preenchimento automático é desativado.

**Passkey** — Uma credencial WebAuthn armazenada em seu próprio conjunto de registros dentro do cofre
criptografado. A chave privada é texto cifrado, liberada apenas para assinatura após um gesto de presença do
usuário; um vínculo opcional não secreto a associa a uma entrada de login. [M7](milestones/m7-passkeys.md)

**Armazenamento de contas** — O modelo original de categoria-para-entradas que mantém entradas de login. Não
mantém mais nada e não é um sistema de contas; o produto não tem login nem conta remota.

**Armazenamento relacional criptografado** — O único banco de dados criptografado que substituiu o
armazenamento de documento inteiro, permitindo gravações por registro e restrições impostas pelo
armazenamento. [M3](milestones/m3-encrypted-data-store.md)

**Metadados** — Nomes de categorias, títulos, notas, contagens. Confidenciais; selados dentro de
um backup ou de um payload de transferência como se fossem um segredo.
[Threat model §1](threat-model.md#5-risco-residual)

**Buffer apagável** — Um buffer de bytes que pode ser zerado, usado para cada segredo
descriptografado em vez de uma string imutável, e a razão pela qual um segredo não precisa
sobreviver até a coleta de lixo ou um despejo de falha.
[M1 §3.2](milestones/m1-secret-safe-vault.md#35-trabalho-de-qualidade-de-release)

---

## Backup e transferência

**Contêiner** — O único formato de backup: um cabeçalho versionado mais um texto cifrado
autenticado sobre o documento inteiro. Usado tanto para backup em arquivo quanto para transferência
via LAN. [M4 §3.1](milestones/m4-zero-trust-transfer.md#35-interface-do-usuário)

**Token de pareamento** — Dados de alta entropia trocados fora de banda para autorizar uma
transferência. Nunca transmitidos pela rede, portanto não podem ser capturados em trânsito.

**PIN de sessão** — Um PIN de baixa entropia gerado por compartilhamento e exibido no dispositivo
remetente. Ele prova que o receptor consegue ver a tela do remetente; nunca contribui para as
chaves de sessão.

**Compartilhamento unidirecional** — Um compartilhamento em que o receptor só pode buscar.
Imposto pelo remetente recusando o caminho de escrita durante toda a sessão, não pelo comportamento
do receptor.

**Sem downgrade silencioso** — Recusar um par antigo em vez de servi-lo com um protocolo mais
fraco. Não há caminho de fallback.

**Entrega única** — Um payload de transferência é servido uma vez e depois não é mais anunciado.

**Mesclagem** — Combinar registros recebidos em um cofre local: o mesmo identificador mantém a
atualização mais recente, um identificador desconhecido é anexado e um tipo de registro
desconhecido é deixado intacto.

---

## Garantia

**Identificador de alegação** — Um rótulo estável como `CRY-04` ou `THR-09`, definido uma vez e
citável a partir de um questionário ou de uma nota de revisão.
[Assurance §7](assurance.md#7-rastreabilidade)

**Propriedade de segurança** — Uma afirmação sobre comportamento que pode ser verificada de fora
da implementação, incluindo seus casos negativos.

**Risco residual** — Exposição que permanece após o design, aceita formalmente em vez de deixada
implícita. [Threat model §5](threat-model.md#5-risco-residual)

**Modelo de divulgação** — O conjunto de regras sobre o que estes documentos publicam e o que
retêm, e por quê. [documentation-set.md](documentation-set.md#modelo-de-divulgação)
