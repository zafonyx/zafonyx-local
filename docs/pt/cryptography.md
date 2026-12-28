# Criptografia

O design criptográfico do Zafonyx Local: quais primitivas protegem o quê, onde as chaves repousam, o que
é necessário para liberá-las e quais partes do design não são comprovadas.

| | |
|---|---|
| **Document status** | Public |
| **Aplica-se a** | 2.0 até 2.4.1 (Shipped); registros de carteira reutilizam as mesmas primitivas |
| **Identificadores de afirmação** | `CRY-nn`, referenciados no [FAQ empresarial](enterprise-faq.md) e na [garantia](assurance.md) |
| **Revisado conforme** | FIPS 197, FIPS 203, FIPS 180-4, RFC 9106, RFC 6238, RFC 8446, WebAuthn Level 2 |

As afirmações aqui tratam de **dados em repouso e dados em trânsito entre dispositivos**. Não são
afirmações de sandboxing em tempo de execução. Onde uma afirmação tem um limite, o limite é declarado na
mesma seção.

---

## 1. Hierarquia de chaves

Uma única chave de cofre de 32 bytes protege o cofre. Todo o resto é ou um wrapper em torno dela ou uma chave
derivada dela para um propósito específico.

```
presença do usuário (biometria / gesto do dispositivo)   ou   PIN do aplicativo
        │
        ▼
chave de wrapping dentro do limite de segurança da plataforma (não exportável)
        │
        ▼
chave de cofre embrulhada  ──►  chave de cofre (32 bytes, apenas em memória, apenas após presença)
                              ├── criptografia autenticada por segredo
                              │     senhas · segredos de autenticador
                              │     chaves privadas de passkey · chaves privadas SSH
                              │     segredos de chave de API · chaves privadas de par de chaves
                              │     segredos de cartão · material de recuperação criptográfica
                              └── chaves derivadas por propósito
                                      ├── chave do banco de dados
                                      └── chave da cópia local do preenchimento automático (Apple)
```

| Chave | Tamanho | Onde repousa | Tempo de vida | Protege |
|-------|---------|--------------|---------------|---------|
| Chave de cofre | 32 bytes | Nunca em repouso sem wrapping | Tempo de vida do processo após presença | Todo registro de segredo |
| Chave de wrapping | Definida pela plataforma | Dentro do chip de segurança ou keystore do SO, não exportável | Tempo de vida do dispositivo | A chave de cofre |
| Registro de wrap | Contém a chave de cofre embrulhada | Em disco | Tempo de vida do dispositivo | Nada por si só; inútil sem a chave de wrapping |
| Chave do banco de dados | Derivada da chave de cofre | Nunca em repouso | Por abertura de armazenamento | O armazenamento relacional |
| Chave de conteúdo de backup | Aleatória por backup | Nunca em repouso | Um contêiner, depois apagada | O documento de backup |
| Chave de wrapping de passphrase | Derivada por KDF | Nunca gravada | Uma abertura de contêiner | A chave de conteúdo de backup |
| Chaves de direção de sessão | Derivadas por transferência | Nunca em repouso | Uma sessão de transferência | Uma direção de uma transferência |
| Nonce por segredo | Aleatório por criptografia | Armazenado ao lado do texto cifrado | Por texto cifrado | Apenas unicidade de nonce |

**`CRY-01`** A chave de cofre nunca sai do dispositivo e nunca é armazenada sem wrapping. Apenas um registro
de wrap repousa em disco.

**`CRY-02`** O formato do texto cifrado do cofre é estável entre versões. Uma mudança de custódia reescreve o
registro de wrap, não o conteúdo do cofre, então alterar o PIN ou o nível de custódia nunca recriptografa
entradas.

**`CRY-03`** A chave do banco de dados não é a chave de cofre. Ela é derivada da chave de cofre apenas para esse
propósito, então a exposição de uma chave derivada não expõe a chave de cofre. Veja
[M3 §3.1](milestones/m3-encrypted-data-store.md#35-falha-e-redefinição).

---

## 2. Primitivas

| Propósito | Primitiva | Classe de parâmetro | Padrão | Afirmação |
|-----------|-----------|---------------------|--------|-----------|
| Criptografia de segredos em repouso | AES-256-GCM | Chave de 256 bits, nonce de 96 bits, tag de 128 bits | FIPS 197, SP 800-38D | `CRY-04` |
| Alongamento de passphrase de backup | Argon2id | Memory-hard; parâmetros viajam com o contêiner e são verificados quanto a limites antes do uso | RFC 9106 | `CRY-05` |
| Acordo de chaves de transferência | ML-KEM-768 | KEM pós-quântico, efêmero por sessão | FIPS 203 | `CRY-06` |
| Selagem de transporte de sessão | Criptografia autenticada com chaves por direção | Uma chave por direção por sessão | — | `CRY-07` |
| Códigos de uso único | TOTP | SHA-1, SHA-256, SHA-512; contagens de dígitos e períodos padrão | RFC 6238 | `CRY-08` |
| Hashing de integridade | Família SHA-2 | 256 bits e acima | FIPS 180-4 | `CRY-09` |
| Assinaturas de passkey | ES256 sobre chaves COSE P-256 | Chaves de credencial WebAuthn | WebAuthn L2, RFC 9052 | `CRY-10` |
| Armazenamento relacional criptografado | SQLCipher sobre SQLite, com chave da chave do banco de dados | A build se recusa a abrir um armazenamento não criptografado | — | `CRY-11` |
| Aleatoriedade | CSPRNG do SO | Toda chave, nonce, token e PIN de sessão | — | `CRY-12` |

**`CRY-04`** Todo registro de segredo — incluindo senhas de login, segredos de autenticador, chaves privadas de
passkey, chaves privadas SSH, segredos de chave de API e as chaves privadas de pares de chaves — é
individualmente criptografado e autenticado sob a chave de cofre com um nonce aleatório novo. Um nonce é
nunca reutilizado sob a mesma chave.

**`CRY-05`** Uma passphrase de backup é alongada com uma KDF memory-hard cujos parâmetros declarados são
lidos do contêiner e verificados quanto a limites *antes* de a KDF executar, então um arquivo forjado não pode
esgotar a memória do dispositivo.

**`CRY-06`** Sessões de transferência usam um KEM pós-quântico efêmero, então uma sessão gravada não pode ser
aberta depois por um adversário quântico, e nenhuma chave de longo prazo é exposta por uma única sessão.

**`CRY-07`** Cada direção de uma sessão de transferência tem sua própria chave. Ambos os lados recusam uma mensagem
reproduzida ou fora da sessão.

**`CRY-08`** Códigos de uso único seguem a RFC 6238. Parâmetros por registro são preservados na importação, então um
código gerado corresponde ao aplicativo de origem.

**`CRY-09`** O hashing de integridade usa SHA-2 em 256 bits e acima. Nem MD5 nem SHA-1 são usados para
uma decisão de integridade.

**`CRY-10`** Assinaturas de passkey usam ES256 sobre chaves COSE P-256 com bibliotecas mantidas, não
primitivas escritas à mão. O registro usa attestation none. Um relying party que exige
attestation não é suportado. Shipped na 2.4.0.

**`CRY-11`** O armazenamento relacional é criptografado sob a chave de banco de dados derivada por propósito. Uma build que
não consegue confirmar que a camada de criptografia está ativa se recusa a abrir o armazenamento em vez de gravar um
cofre não criptografado.

**`CRY-12`** Todo material de chave, nonces, tokens de pareamento e PINs de sessão vêm do CSPRNG do sistema
operacional. Nenhum PRNG em nível de aplicação é usado para nada relevante à segurança.

Parâmetros que são fixados por um padrão publicado são citados exatamente acima, porque omiti-los
apenas obscureceria um padrão já em domínio público. Valores de ajuste do produto — contagens de tentativas,
cooldowns, custo de KDF, timeouts — são publicados como faixas ou declarações qualitativas; a
política e sua justificativa estão em [documentation-set.md](documentation-set.md#modelo-de-divulgação).

---

## 3. Níveis de custódia de chaves

O produto visa um **nível de capacidade** e usa o mais alto que o dispositivo consegue satisfazer.
A detecção ocorre em tempo de execução e nunca é obtida de um flag configurável pelo usuário. Um dispositivo que reporta
um chip de segurança mas não consegue completar a operação é tratado como não tendo um.

| Nível | Custódia | O que libera a chave | Pasta de dados do aplicativo copiada |
|-------|----------|----------------------|--------------------------------------|
| A | Chip de segurança do dispositivo | Biometria do SO ou credencial do dispositivo | Não consegue desembrulhar |
| B | Chip de segurança do dispositivo | Prompt de credencial do dispositivo | Não consegue desembrulhar |
| C | Chip de segurança do dispositivo | PIN do aplicativo, verificado dentro do chip | Não consegue desembrulhar; limite de tentativas imposto pelo chip |
| D | Keystore do SO, sem chip | Gesto do SO | Não consegue desembrulhar silenciosamente; mais fraco se todo o perfil do usuário for copiado |
| E | Wrap memory-hard a partir do PIN do aplicativo | PIN do aplicativo | Pode ser atacado offline; usado apenas quando nada acima está disponível |

**Cobertura de plataformas**

| Plataforma | Melhor nível disponível |
|------------|--------------------------|
| Windows | TPM 2.0 com Windows Hello onde presente (A/B/C), keystore do SO caso contrário (D), wrap por PIN como piso (E) |
| macOS, iOS | Secure Enclave, liberado após um prompt de credencial do dispositivo (A/B) |
| Android | Android Keystore / StrongBox onde presente (A/B/C), wrap por PIN em emuladores e dispositivos sem ele (E) |
| Linux (Planned) | Keystore do SO (D) com wrap por PIN como piso (E); um nível com suporte de chip está Planned |

**`CRY-13`** Em toda plataforma onde o nível A, B ou C está em uso, um processo executando como o usuário
logado não consegue obter a chave de cofre do disco sem que o usuário aprove uma liberação.

**`CRY-14`** A afirmação "hardware-sealed" aplica-se apenas a Windows, macOS, iOS e Android. No
Linux, quando for Shipped, a chave de cofre é protegida pelo armazenamento seguro do SO, e uma pasta de dados do aplicativo
copiada não é inútil para o mesmo usuário ali. Este limite é repetido onde quer que a afirmação apareça.

Comportamento completo dos níveis, tempo de vida da sessão e tratamento de PIN: [M2](milestones/m2-hardware-root-of-trust.md).

---

## 4. Tratamento de segredos em memória

**`CRY-15`** Um segredo descriptografado é mantido em um buffer de bytes apagável com exatamente um proprietário, e é
limpo quando não está mais sendo exibido. Um segredo nunca é convertido em um tipo de string imutável
dentro do fluxo do cofre, então não pode sobreviver até a coleta de lixo ou em um dump de falha.

**`CRY-16`** Material de segredo descriptografado nunca é gravado em um log, um relatório de falha, um arquivo de diagnóstico
ou um corpo de rede. Apenas metadados de ciclo de vida e de erro são registrados.

**`CRY-18`** A assinatura pelo agente SSH libera uma chave privada SSH apenas para a operação de assinatura, após
aprovação por solicitação. A chave é usada apenas para assinar e é limpa da memória de trabalho
imediatamente depois; ela nunca sai do cofre como texto claro. Alvos de host opcionais na entrada SSH
limitam quais hosts podem receber essa chave.

**`CRY-19`** Onde a extensão Autofill da Apple mantém uma cópia local de registros de login, essa cópia é
selada sob uma chave derivada por finalidade, contém apenas os campos necessários para oferecer e preencher um login, e
é limpa quando o cofre é bloqueado ou o preenchimento automático é desativado.

Lacunas residuais nesta área — texto de método de entrada, caminhos de colagem, gerenciadores de área de transferência e a ausência
de isolamento fora do heap — estão listadas em [questões abertas](open-questions.md#2-limitações-conhecidas)
em vez de em uma nota de rodapé.

---

## 5. Criptografia de envelope para backups e transferência

Um backup é um cabeçalho versionado mais um texto cifrado autenticado sobre todo o documento.

```
passphrase ──KDF memory-hard──► chave de wrapping ──► desembrulhar chave de conteúdo ──► descriptografar documento
```

- A chave de conteúdo é aleatória, usada uma vez e apagada após o uso.
- Todo segredo dentro do documento mantém seu próprio texto cifrado, re-selado sob a chave de conteúdo, então
  nenhum segredo jamais aparece como texto simples em um documento que sai do dispositivo.
- O cabeçalho carrega apenas o que um leitor precisa para abrir o corpo: versão do formato, parâmetros de KDF
  e a chave de conteúdo embrulhada. Campos do cabeçalho são autenticados; alterar qualquer um deles invalida
  o corpo.
- Para transferência em LAN, o material da passphrase é um token de pareamento mais um PIN por sessão. O token
  tem alta entropia e nunca é transmitido; o PIN tem baixa entropia e nunca contribui para as chaves de sessão,
  então não há nada para um atacante offline testar.

**`CRY-17`** Um arquivo de backup roubado não revela senhas, nomes de categorias, títulos de entradas nem
chave de cofre.

Design completo e alternativas rejeitadas: [M4](milestones/m4-zero-trust-transfer.md).

---

## 6. Mapeamento de padrões

Fornecido para que um revisor possa verificar nosso vocabulário contra fontes reconhecidas.

| Área | Padrão | Como este design se relaciona |
|------|--------|-------------------------------|
| Criptografia simétrica | FIPS 197, NIST SP 800-38D | AES-256-GCM em sua construção padrão |
| Vocabulário de gerenciamento de chaves | NIST SP 800-57 Part 1 | "Wrap", "chave derivada" e "tempo de vida da chave" usados no sentido padrão |
| KEM pós-quântico | FIPS 203 (ML-KEM) | ML-KEM-768 |
| Hashing de senhas / KDF | RFC 9106 (Argon2) | Argon2id, memory-hard |
| Senhas de uso único | RFC 6238 (TOTP) | Parâmetros por registro preservados na importação |
| Autenticação de transporte | Vocabulário RFC 8446 | Não é TLS; o padrão de selagem segue o mesmo modelo de registro autenticado |
| Credenciais WebAuthn | WebAuthn Level 2, RFC 9052 (COSE), RFC 8949 (CBOR) | Shipped, M7 |
| Tratamento de vulnerabilidades | ISO/IEC 29147, ISO/IEC 30111 | Referenciado em [SECURITY.md](SECURITY.md) |

Nomear um padrão descreve a construção que implementamos. Isso **não** significa que o produto é
validado, certificado ou aprovado sob esse padrão. Veja [garantia](assurance.md).

---

## 7. O que não é afirmado

- **Nenhuma validação FIPS 140-3.** Módulos validados não são usados nem afirmados. AES-256-GCM e o
  KEM pós-quântico seguem os padrões nomeados; isso não é uma certificação.
- **Nenhuma verificação formal.** O design foi revisado, não verificado por máquina nem provado.
- **Nenhuma auditoria criptográfica de terceiros ainda.** Veja [garantia](assurance.md).
- **Nenhuma proteção contra um sistema operacional comprometido**, e nenhuma contra código injetado no
  processo durante uma operação criptográfica. No nível E, nenhuma proteção contra ataque offline
  ao PIN.
- **Nenhum sigilo direto (forward secrecy) para o conteúdo do cofre.** A chave de cofre é de longa duração por design; a efemeridade
  por sessão aplica-se apenas a sessões de transferência.
- **Nenhuma criptografia negável e nenhum volume oculto.** Há um cofre e ele é o que diz ser.
- **Nenhum preenchimento automático de códigos de verificação.** O preenchimento automático de senhas preenche apenas
  nomes de usuário e senhas de login; códigos de uso único permanecem no autenticador integrado.
- **Nenhum agente SSH no iOS ou Android.** Essas plataformas armazenam entradas de chave SSH mas não executam o
  agente; o agente SSH é distribuído apenas no macOS e no Windows.

---

## 8. Proveniência

Derivado do comportamento criptográfico Shipped de 2.0 até 2.4.1 conforme descrito em
[M0](milestones/m0-foundation.md#33-criptografia-e-armazenamento-de-chaves),
[M1](milestones/m1-secret-safe-vault.md#32-tratamento-de-segredos-apenas-em-bytes),
[M2](milestones/m2-hardware-root-of-trust.md),
[M3](milestones/m3-encrypted-data-store.md) e
[M4](milestones/m4-zero-trust-transfer.md), com
[M7](milestones/m7-passkeys.md) para a suíte de assinatura de passkey, e os recursos entregues nas versões 2.3.4 e
2.3.8 (preenchimento automático de senhas, tipos de entrada do cofre e assinatura pelo agente SSH). Escolhas de API por
plataforma, nomes de itens do keystore, layouts de rede e parâmetros exatos de custo são omitidos sob o
[modelo de divulgação](documentation-set.md#modelo-de-divulgação).
