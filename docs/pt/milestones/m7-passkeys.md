# M7 — Passkeys

| | |
|---|---|
| **Release** | 2.4.0 |
| **Status** | Shipped |
| **Depende de** | M2 (presença por hardware), M3 (armazenamento relacional criptografado), M4 (backup selado e mesclagem) |
| **Desbloqueia** | — |
| **Tema** | Armazenar credenciais WebAuthn e atuar como autenticador de plataforma |

---

## 1. Objetivo

Armazenar passkeys no cofre e expor o Zafonyx Local como um autenticador de plataforma, para que um navegador ou
aplicativo nativo possa criar e usar uma passkey sem uma extensão de navegador.

Shipped na 2.4.0. Em uma plataforma com um provedor de sistema, o sistema operacional encaminha uma solicitação WebAuthn
ao Zafonyx Local, a credencial é criada ou uma asserção é assinada a partir do cofre criptografado, e o resultado
retorna à relying party. Uma plataforma sem provedor ainda armazena e sincroniza passkeys; ela não cria nem faz login
em um site.

---

## 2. Problema

Antes da 2.4.0, o cofre armazenava senhas, códigos de autenticador e tipos de entrada, mas não credenciais WebAuthn.
À medida que os serviços migram para passkeys, um gerenciador de senhas que não consegue armazenar uma torna-se um
registro parcial das contas de um usuário.

Uma passkey não é uma senha nem uma semente de autenticador:

| Propriedade | Senha / código de uso único | Passkey |
|----------|--------------------------|---------|
| Segredo | Segredo simétrico ou semente | Chave privada assimétrica |
| Verificação | O servidor compara ou deriva um código | A relying party verifica uma assinatura sobre um desafio |
| Identidade | Serviço mais nome de usuário | Identificador da relying party mais credencial e user handle |
| Contador | Nenhum | Contador de assinatura opcional |
| Presença do usuário | Desbloqueio do app | Gesto da plataforma no momento da asserção |

Passkeys também exigem uma integração com o sistema operacional. Uma implementação apenas em Flutter não pode ser um autenticador de plataforma por si só.

---

## 3. Design

### 3.1 Fundação (concluída em marcos anteriores)

- Aplicativo Flutter multiplataforma com um cofre local criptografado.
- Chave do cofre protegida por hardware, liberada por um gesto do usuário (M2).
- Armazenamento relacional criptografado (M3).
- Contêiner de backup selado e transferência local autenticada (M4).

### 3.2 Armazenamento de credenciais

Uma passkey é seu próprio tipo de registro em seu próprio armazenamento dentro do armazenamento relacional criptografado.
Um vínculo opcional não secreto associa uma passkey a uma entrada de conta, para que uma passkey salva apareça na
entrada correspondente do cofre.

Um registro de credencial contém um identificador público de credencial, o identificador da
relying party, um user handle, a chave pública, a chave privada, um contador de assinatura
opcional, os transportes suportados pela credencial, um rótulo de exibição e carimbos de data/hora de
criação e atualização.

Apenas a **chave privada é texto cifrado**, descriptografada durante a assinatura e apagada
imediatamente depois. A chave pública e o identificador da credencial não são segredos; o
identificador da relying party, o user handle e o contador são metadados confidenciais.

Regras principais:

- A chave privada nunca é armazenada em texto claro e é apagada imediatamente após a assinatura.
- A chave pública e o identificador da credencial não são segredos.
- O identificador da relying party e o user handle são necessários para associar uma asserção ao serviço e à conta corretos.
- O contador de assinatura é preservado através de backup e mesclagem.

### 3.3 Autenticador de plataforma

| Plataforma | Provedor |
|----------|----------|
| Windows | Provedor de passkeys do Windows no Windows 11 22H2 ou posterior: ative o provedor de passkeys do Windows no app em Settings → Privacy, depois ative o Zafonyx Local em Windows Settings → Accounts → Passkeys → Advanced options e confirme com o Windows Hello. O Chrome e o Edge podem criar e usar passkeys; cada criação ou login pede para desbloquear com o Windows Hello ou o PIN. O Windows 10 armazena e sincroniza passkeys sem atuar como provedor |
| macOS | Provedor de credenciais do sistema no macOS 14 ou posterior, ativado em System Settings → General → AutoFill & Passwords. O Safari pode criar novas passkeys; o Chrome pode usar passkeys já salvas. O Touch ID ou a senha do dispositivo desbloqueia uma solicitação |
| iOS / iPadOS | Provedor de credenciais do sistema no iOS/iPadOS 17 ou posterior, ativado em Settings → General → AutoFill & Passwords. Os navegadores usam a folha do sistema, então o Zafonyx Local pode ser escolhido lá. O Face ID, o Touch ID ou a senha do dispositivo desbloqueia uma solicitação |
| Android | Provedor de credenciais no Android 14 ou posterior; o Zafonyx Local pode ser escolhido como provedor de credenciais para apps e para o Chrome. Versões mais antigas do Android armazenam e sincronizam passkeys sem atuar como provedor |

Nenhuma integração de autenticador de plataforma é alegada para Linux (planejado) ou visionOS. No Linux,
as passkeys são apenas armazenadas e sincronizadas.

**Trabalho de padrões:** WebAuthn Level 2 ou posterior, codificação de chaves COSE, CBOR e ES256 sobre chaves P-256,
usando bibliotecas mantidas em vez de primitivas escritas à mão. O registro usa attestation `none`;
attestation packed não é implementada.

**Fluxo:**

```
navegador / app → UI WebAuthn do SO → provedor de credenciais do Zafonyx Local
  criar:  validar o identificador da relying party → gerar um par de chaves
          → armazenar a chave privada criptografada → retornar a attestation
  obter:  corresponder credencial e identificador da relying party
          → exigir presença do usuário → assinar o desafio → retornar a assertion
```

O gesto do SO é a verificação de presença do usuário. Um autenticador de plataforma não deve assinar silenciosamente.

### 3.4 Autenticação local (majoritariamente concluída)

| Método | Status |
|--------|--------|
| PIN do app | Concluído |
| Biometria do dispositivo | Concluído |
| Chave de segurança de hardware como método de desbloqueio | Opcional, não obrigatório |

### 3.5 Transferência

Passkeys viajam no mesmo contêiner de backup selado que contas e itens de autenticador — sincronização local,
compartilhamento unidirecional e exportação de arquivo todos os carregam — recriptografadas sob a chave de destino.
Uma passkey restaurada é associada à sua entrada de conta no dispositivo receptor.

Um dispositivo na 2.4.0 ou posterior recebe passkeys; uma build mais antiga ainda sincroniza senhas e
itens de autenticador.

### 3.6 Importação e re-registro guiado

- **Importação do sistema:** na Apple, o iOS 26 ou o macOS 26 permite exportar do app Passwords para o
  Zafonyx Local, com senhas, códigos de verificação e passkeys passando juntos. No Android 14 ou posterior,
  importe do Google Password Manager.
- **Importação de arquivo:** Apple Passwords (apenas dispositivos Apple), 1Password, Bitwarden, Chrome / Edge e
  LastPass. Senhas e códigos de verificação vão para uma categoria com o nome do fornecedor. Um arquivo de exportação
  não é criptografado e deve ser excluído após a importação.
- O re-registro guiado enfileira sites para que uma nova passkey possa ser criada com o Zafonyx Local selecionado.
  Ele não carrega material de chave privada; o usuário cria a nova passkey em cada site e remove a
  cópia antiga somente depois que a nova estiver salva.

### 3.7 Daemon local e extensão de navegador (não construído)

Um daemon WebAuthn local e uma extensão de navegador complementar foram rejeitados como arquitetura. O
provedor de credenciais do sistema operacional é o único caminho para passkeys; nenhum serviço WebAuthn de loopback ou
extensão de navegador é distribuído ou planejado.

---

## 4. Decisões e alternativas rejeitadas

| Decisão | Por quê |
|----------|-----|
| Autenticador de plataforma do sistema, não extensão primeiro | Experiência nativa, sem instalação por navegador, presença do usuário mediada pelo SO |
| Chave privada criptografada sob a chave do cofre | Mesmo modelo em repouso que senhas e sementes de autenticador |
| Assinar somente após um gesto do SO | Um autenticador de plataforma não deve emitir asserção sem presença do usuário |
| Armazenamento separado de passkeys com um vínculo opcional a uma entrada de conta | Corresponde ao invariante de um tipo de registro por armazenamento, mantendo a passkey visível em sua entrada do cofre |
| Passkeys viajam pelo contêiner selado existente | Nenhum transporte novo; recriptografar por identificador |
| Apenas provedores de plataforma, sem ponte local | Sem serviço de loopback e sem manutenção por navegador; o provedor do SO é a fronteira de segurança |
| Attestation `none` | Nenhuma chave ou certificado de attestation é emitido; um relying party que exige attestation está fora do escopo |

Rejeitados: um produto apenas de extensão, uma chave privada em texto claro, assinatura sem presença do usuário, um serviço separado de sincronização de passkeys na nuvem e um daemon WebAuthn local.

---

## 5. Componentes

| Responsabilidade | Papel |
|----------------|------|
| Registros de passkey | Campos, chaves de correspondência, mesclagem, lista de backup |
| Integração com o armazenamento criptografado | Novo conjunto de registros, atualização de esquema, recriptografia na restauração, mesclagem por identificador |
| Motor WebAuthn | Tratamento de desafios, codificação COSE e CBOR, geração de chaves ES256, assinatura de asserções |
| Provedores de plataforma | Integração com o provedor de credenciais do SO para Windows, macOS, iOS/iPadOS e Android |
| Importação e migração | Importação do sistema e de arquivos de fornecedores, fila de re-registro guiado |
| Backup e transferência | Lista de passkeys na sincronização, no compartilhamento e na exportação; recriptografia na restauração |
| UI | Exibição de passkeys na entrada correspondente do cofre, telas de importação e re-registro |

---

## 6. Security properties

- [x] Uma passkey pode ser criada a partir de um navegador ou app nativo através do prompt do SO, com o app como provedor, no Windows 11 22H2+, macOS 14+, iOS/iPadOS 17+ e Android 14+.
- [x] A chave privada é texto cifrado em repouso e texto claro apenas durante a assinatura.
- [x] Uma asserção exige um gesto de presença do usuário; não há caminho de assinatura silenciosa.
- [x] A correspondência de relying party e user handle impede que uma credencial seja usada para outro serviço.
- [x] O contador de assinatura é atualizado após uma asserção e sobrevive a backup e mesclagem.
- [x] Uma passkey faz ida e volta pelo contêiner de backup selado e pela transferência local com recriptografia.
- [x] Uma plataforma sem provedor armazena e sincroniza passkeys sem oferecer criação ou login.
- [x] Nenhuma extensão de navegador é necessária para o caminho principal.

---

## 7. Riscos e lacunas residuais

| Risco | Status |
|------|--------|
| As APIs de autenticador do SO diferem por plataforma e exigem registro de provedor | Shipped por plataforma; a interface voltada ao app permanece estreita |
| Sem integração de autenticador de plataforma no Linux (planejado) ou visionOS | Lacuna conhecida; a integração com autenticador de plataforma não é alegada em nenhum dos dois, e o Linux apenas armazena e sincroniza passkeys |
| A attestation é `none` | Aceito; um relying party que exige attestation não é suportado |
| Passkeys são de alto valor e difíceis de fazer backup | Incluídas no backup selado e na transferência desde o primeiro dia |
| A assinatura exige um cofre desbloqueado | Portão de presença antes da assinatura; a chave do cofre nunca é mantida em um buffer de texto claro de longa duração |
| Builds mais antigas não recebem passkeys em uma transferência | Um dispositivo na 2.4.0 ou posterior recebe passkeys; uma build mais antiga ainda sincroniza senhas e itens de autenticador |
| A cobertura de navegadores difere por plataforma | Documentada por plataforma em §3.3; o Chrome no macOS usa passkeys salvas, o Safari as cria |

---

## 8. Provenance

Derivado do comportamento Shipped da versão 2.4.0 e do histórico público de releases. Superfícies de API de plataforma, identificadores de bundle e localizações de código-fonte são omitidos sob o modelo de divulgação no [índice](../documentation-set.md).
