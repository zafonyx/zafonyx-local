# M7 — Passkeys

| | |
|---|---|
| **Release** | 2.6.0 |
| **Status** | Planned — apenas roadmap, sem implementação |
| **Depende de** | M2 (presença por hardware), M4 (backup selado e mesclagem), M5 (padrão de armazenamento por registro) |
| **Desbloqueia** | — |
| **Tema** | Armazenar credenciais WebAuthn e atuar como autenticador de plataforma |

---

## 1. Objetivo

Armazenar passkeys no cofre e expor o Zafonyx Local como um autenticador de plataforma, para que um navegador ou aplicativo nativo possa criar e usar uma passkey sem uma extensão de navegador.

Sucesso significa: um usuário registra uma passkey em um site, o sistema operacional encaminha a solicitação ao Zafonyx Local, a credencial é criada ou uma asserção é assinada a partir do cofre criptografado, e o resultado retorna à relying party.

---

## 2. Problema

O cofre armazena senhas e códigos de autenticador, mas não credenciais WebAuthn. À medida que os serviços migram para passkeys, um gerenciador de senhas que não consegue armazenar uma torna-se um registro parcial das contas de um usuário.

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

Registro conceitual:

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

**A alocação de armazenamento é uma decisão em aberto.** Uma proposta inicial anexava uma passkey a uma entrada de conta. Isso conflita com o invariante de um tipo de registro por armazenamento que os itens de autenticador, cartões e registros de cripto seguem. A forma recomendada é um armazenamento de passkeys separado e uma lista de passkeys no payload de backup, com um vínculo opcional não secreto a uma entrada de conta. Qualquer que seja a escolha, ela deve ser resolvida antes da implementação; veja [open-questions.md](../open-questions.md).

### 3.3 Autenticador de plataforma

| Plataforma | Abordagem |
|----------|----------|
| Windows | Registrar-se no provedor de passkeys do SO para que prompts do sistema e do navegador possam ser encaminhados ao app |
| macOS | Fornecer a integração com o provedor de credenciais do sistema |
| Linux (planejado) | Não há provedor de passkeys uniforme no SO hoje; fora do escopo para 2.6.0 |
| iOS / Android | Decisão de escopo pendente — veja [open-questions.md](../open-questions.md) |

**Trabalho de padrões:** WebAuthn Level 2 ou posterior, codificação de chaves COSE, CBOR e suítes de assinatura ES256/EdDSA, usando bibliotecas mantidas em vez de primitivas escritas à mão.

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

Passkeys devem viajar no mesmo contêiner de backup selado que contas e itens de autenticador, recriptografadas sob a chave de destino. O padrão de mesclagem é o estabelecido no M4: mesmo identificador, o tempo de atualização mais recente vence.

### 3.6 Daemon local e extensão de navegador (opcional, por último)

Somente se o autenticador do sistema se mostrar insuficiente para um navegador ou sistema
operacional suportado é que uma ponte local seria considerada, emparelhada com uma extensão de
navegador complementar. Ela adicionaria uma superfície de ataque de rede local e manutenção por
navegador, então é adiada até que o autenticador de plataforma seja entregue e a lacuna seja
real. Nenhuma ponte está projetada ou agendada.

---

## 4. Decisões e alternativas rejeitadas

| Decisão | Por quê |
|----------|-----|
| Autenticador de plataforma do sistema, não extensão primeiro | Experiência nativa, sem instalação por navegador, presença do usuário mediada pelo SO |
| Chave privada criptografada sob a chave do cofre | Mesmo modelo em repouso que senhas e sementes de autenticador |
| Assinar somente após um gesto do SO | Um autenticador de plataforma não deve emitir asserção sem presença do usuário |
| Extensão de navegador adiada | O daemon é um fallback, não a arquitetura |
| Passkeys viajam pelo contêiner selado existente | Nenhum transporte novo; recriptografar por identificador |

Rejeitados: um produto apenas de extensão, uma chave privada em texto claro, assinatura sem presença do usuário e um serviço separado de sincronização de passkeys na nuvem.

**Em aberto:** se as passkeys ficam em um armazenamento separado ou embutidas em uma entrada de conta, e quais plataformas estão no escopo para 2.6.0.

---

## 5. Componentes

| Responsabilidade | Papel |
|---------------|------|
| Registros de passkey | Campos, chaves de correspondência, mesclagem, lista de backup |
| Integração com o armazenamento criptografado | Novo conjunto de registros e uma atualização de esquema |
| Motor WebAuthn | Tratamento de desafios, codificação, construção de asserções |
| Provedores de plataforma | Registro no SO e a ponte para o app, por plataforma |
| Backup e transferência | Lista opcional de passkeys, recriptografia na restauração |
| UI | Lista de passkeys, detalhe, recurso de vínculo com conta |

---

## 6. Security properties

- [ ] Uma passkey pode ser criada a partir de um navegador ou app nativo através do prompt do SO, com o app como provedor.
- [ ] A chave privada é texto cifrado em repouso e texto claro apenas durante a assinatura.
- [ ] Uma asserção exige um gesto de presença do usuário; não há caminho de assinatura silenciosa.
- [ ] A correspondência de relying party e user handle impede que uma credencial seja usada para outro serviço.
- [ ] O contador de assinatura é atualizado após uma asserção e sobrevive a backup e mesclagem.
- [ ] Uma passkey faz ida e volta pelo contêiner de backup selado e pela transferência local com recriptografia.
- [ ] Cada plataforma suportada documenta seu caminho de provedor; uma plataforma não suportada mostra um estado claro em vez de falhar de forma opaca.
- [ ] Nenhuma extensão de navegador é necessária para o caminho principal.

---

## 7. Riscos e itens em aberto

| Risco | Mitigação |
|------|------------|
| As APIs de autenticador do SO diferem e podem exigir registro ou assinatura privilegiados | Prototipar os caminhos de Windows e macOS cedo; manter a interface voltada ao app estreita |
| Linux não tem uma API uniforme de autenticador de plataforma | Manter 2.6.0 para Windows e macOS; revisitar Linux quando a plataforma for entregue |
| Attestation e validação de relying party são fáceis de errar | Preferir APIs de plataforma; testar com serviços reais |
| Passkeys são de alto valor e difíceis de fazer backup | Incluí-las no backup selado e na transferência desde o primeiro dia |
| Armazenamento separado vs registro embutido | Decidir antes do trabalho de esquema; o restante da arquitetura favorece um armazenamento separado |
| A assinatura exige um cofre desbloqueado | Definir o fluxo de desbloqueio e presença; nunca manter a chave do cofre em um buffer de texto claro de longa duração |
| Lacunas de cobertura de navegadores | O daemon e a extensão são o fallback, não o plano |

---

## 8. Provenance

Resume o escopo de 2.6.0 conforme planejado; nenhuma parte dele está implementada. Superfícies de API de plataforma, identificadores de bundle e localizações de código-fonte são omitidos sob o modelo de divulgação no [índice](../documentation-set.md).
