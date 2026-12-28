# 00 — Visão geral dos marcos

**Produto:** Zafonyx Local
**Linha de versão atual:** 2.4.1
**Plataformas:** Windows, macOS, iOS, visionOS, Android (Linux planejado; web não suportado)
**Modelo:** Local-first. O cofre e sua chave permanecem no dispositivo; nenhum servidor detém qualquer um dos dois.

Relacionado: [criptografia](../cryptography.md) para a hierarquia de chaves completa,
[modelo de ameaças](../threat-model.md) para cobertura de adversários e risco residual,
[proteção de dados](../data-protection.md) para o que pode sair do dispositivo, e
[garantia](../assurance.md) para o que é verificado.

---

## 1. Arquitetura em resumo

```
┌───────────────────────────────────────────────────────────────┐
│ Interface do usuário                                          │
│  tela de bloqueio · contas · autenticador · títulos           │
│  carteira (planejado) · transferência · configurações         │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Serviços da aplicação                                         │
│  registros do autenticador · registros de passkey             │
│  registros de cartões / cripto (planejado) · armazenamento    │
│  criptografado · contêiner de backup · sessão de transferência│
│  área de transferência · pontuação de segurança               │
│  direito de compra                                            │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Camada de chave do cofre — uma interface, backends por        │
│ plataforma                                                    │
│  chip de segurança do dispositivo · keystore do SO ·          │
│  encapsulamento por PIN da aplicação                          │
│                                                               │
│  registro de encapsulamento · liberação condicionada à        │
│  presença · sessão protegida                                  │
└───────────────┬───────────────────────────────────────────────┘
                │
        chave do cofre (32 bytes)
        ├── criptografia autenticada por segredo
        └── derivação de chave por finalidade (ex.: chave do banco de dados)
```

**Hierarquia de chaves**

```
presença do usuário (biometria / gesto do dispositivo)   ou   PIN do app
        │
        ▼
chave de encapsulamento de hardware ou do SO  →  chave do cofre encapsulada (registro de encapsulamento)
        │
        ▼
chave do cofre de 32 bytes
        ├── criptografia autenticada: senhas, segredos do autenticador, backups
        └── chave derivada por finalidade: banco de dados criptografado
```

A chave do cofre tem sempre 32 bytes e o formato de seu texto cifrado não muda. Cada marco altera apenas **onde a chave repousa** e **o que ela protege**.

---

## 2. Dependências entre marcos

```mermaid
graph LR
  M0[M0 Fundação] --> M1[M1 Cofre seguro para segredos]
  M1 --> M2[M2 Raiz de confiança em hardware]
  M1 --> M3[M3 Armazenamento de dados criptografado]
  M2 --> M4[M4 Transferência zero-trust]
  M3 --> M4
  M4 --> M5[M5 Carteira: cartões bancários]
  M5 --> M6[M6 Carteira cripto]
  M2 --> M7[M7 Passkeys]
  M3 --> M7
  M4 --> M7
```

- M2 e M3 são independentes entre si, mas ambos alimentam M4.
- M4 precisa da camada de chave encapsulada para a chave do banco de dados e do banco de dados criptografado como alvo de mesclagem transacional.
- M7 foi Shipped na 2.4.0 e se baseia no armazenamento criptografado e no contêiner selado, não no M5.
- M5 / M6 permanecem aditivos: não devem reabrir as decisões de armazenamento ou criptografia tomadas em M1–M4.

---

## 3. Invariantes transversais

| # | Invariante | Consequência |
|---|-----------|-------------|
| 1 | A chave do cofre nunca sai do dispositivo e nunca é armazenada sem encapsulamento | Apenas um registro de encapsulamento repousa em disco; a chave viva é uma sessão nativa protegida, não um buffer de longa duração no nível da aplicação |
| 2 | Segredos são bytes, não strings | Buffers apagáveis com um único dono; o texto cifrado pode ser texto porque não precisa ser apagado |
| 3 | Todo buffer de segredo tem exatamente um dono | Auxiliares emprestam, donos limpam |
| 4 | Nenhum segredo em logs, relatórios de falha ou saída de diagnóstico | Tokens, PINs, senhas, sementes do autenticador e códigos de pareamento brutos são excluídos |
| 5 | A confidencialidade cobre conteúdo e metadados | Nomes de categorias, títulos, notas e contagens não devem vazar em um backup ou corpo de transferência |
| 6 | Nenhum downgrade silencioso | Pares antigos são recusados em vez de receberem um protocolo mais fraco |
| 7 | Um esquema por tipo de registro | Contas, itens do autenticador, passkeys, cartões e backups cripto têm cada um seu próprio armazenamento e chave de backup |
| 8 | Local-first | Sem relay em nuvem, sem chave no lado do servidor, sem conta necessária para o funcionamento do cofre |
| 9 | O PIN de bloqueio do dispositivo é uma credencial do dispositivo | Nunca transmitido, nunca usado como chave de transferência, nunca armazenado em texto claro onde o hardware possa selá-lo |
| 10 | A presença do usuário é necessária para liberar a chave | Um processo em segundo plano não pode desencapsular o cofre lendo um arquivo |

---

## 4. Modelo de ameaças

A coluna de proteção descreve a versão atual. Onde uma ameaça foi apenas parcialmente coberta em versões anteriores, o marco que a encerrou é nomeado; a natureza da lacuna anterior é deliberadamente não descrita.

| Ameaça | Proteção |
|--------|------------|
| Disco roubado ou pasta de dados do app copiada | Encapsulamento por hardware; uma pasta copiada não pode ser desencapsulada em nenhuma plataforma com suporte de hardware (M2) |
| Malware executando como o usuário conectado | O desencapsulamento exige um gesto do usuário ou o PIN do hardware, não uma leitura de arquivo (M2) |
| Despejo de falha ou snapshot de processo | Sessão nativa protegida e buffers apagáveis em vez de uma chave em texto claro de longa duração (M1, M2) |
| Observador na LAN durante pareamento ou transferência | Handshake pós-quântico; todo corpo selado; o token nunca é transmitido (M4) |
| Arquivo de backup roubado | Documento inteiro selado sob uma chave derivada de frase secreta; nenhum metadado em claro (M4) |
| Par antigo forçando uma troca mais fraca | Versão de protocolo explícita; pares antigos recusados; sem fallback (M4) |
| Força bruta offline do PIN do app | Contador de hardware ou encapsulamento com custo de memória (M2); risco residual apenas em dispositivos sem hardware de segurança |
| Um tipo de registro opcional vazando para os dados de conta | Um armazenamento por tipo de registro; o armazenamento de contas nunca contém um cartão, semente ou passkey (M7 Shipped; M5–M6 planejados) |
| Uso silencioso de uma passkey | Um gesto da plataforma é exigido para cada asserção (M7) |

**Risco residual aceito:** um processo que já é o mesmo usuário e consegue observar o app durante uma operação criptográfica. O encapsulamento por hardware fortalece cópias offline e memória em repouso; não derrota injeção de código. Veja [open-questions.md](../open-questions.md) §4 para o alcance de cada afirmação.

---

## 5. Pilha de tecnologia

| Camada | Escolha | Notas |
|-------|--------|-------|
| UI | Flutter / Dart | 13 locales |
| Cifra do cofre | AES-256-GCM | Criptografia autenticada por segredo |
| Banco de dados | SQLCipher | Armazenamento relacional criptografado |
| KDF de frase secreta | Argon2id | Com custo de memória; parâmetros viajam com o contêiner |
| KEM pós-quântico | ML-KEM-768 | Efêmero por sessão de transferência |
| Custódia de chaves | Keystore do SO ou chip de segurança do dispositivo | Liberada apenas após presença do usuário; veja M2 |
| Códigos de uso único | RFC 6238 | Múltiplos algoritmos, contagens de dígitos e períodos |
| Leitura de códigos | QR | Pareamento e importação do autenticador |
| Desbloqueio da loja | Compra no app da plataforma | Desbloqueio único |
| Relatórios de falha | Serviço de terceiros opcional, com opt-out | Sem conteúdos do cofre, segredos ou área de transferência |

---

## 6. Cronograma de versões

| Versão | Marco | Status | Destaque |
|---------|-----------|--------|----------|
| 2.0 – 2.1 | M0 | Shipped | Shell do app, cofre local, desbloqueio da loja |
| 2.2.0 | M1 | Shipped | Autenticador integrado |
| 2.2.2 | M1 | Shipped | Segredos apenas em bytes, limpeza da área de transferência, correções de estabilidade |
| 2.2.6 | M1 | Shipped | Renomeação do produto |
| 2.2.7 | M2 | Shipped | Custódia de chaves condicionada à presença a partir de um chip de segurança do dispositivo |
| 2.2.8 | M3 | Shipped | Banco de dados relacional criptografado |
| 2.3.0 | M4 | Shipped | Contêiner de backup com frase secreta, compartilhamento unidirecional, pareamento pós-quântico |
| 2.4.0 | M7 | Shipped | Armazenamento de passkeys, autenticador da plataforma, importação, sincronização |
| 2.5.0 | M5, M6 | Planned | Conta / Carteira / Títulos, cartões bancários e registros de backup de criptomoedas |

---

## 7. O que cada marco desbloqueia

| Marco | Resultado visível ao usuário | Resultado arquitetural |
|-----------|----------------------|-----------------------|
| M0 | Um gerenciador de senhas local em cinco plataformas | Modelo de categoria/entrada, criptografia por segredo, tela de bloqueio |
| M1 | Códigos do autenticador dentro do app; cópia e entrada mais seguras | Armazenamento separado do autenticador; tratamento de segredos em nível de bytes |
| M2 | Desbloqueio com um gesto do dispositivo; chave selada em um chip de segurança | Camada de custódia de chaves; registro de encapsulamento; sessão protegida |
| M3 | Cofre transacional mais rápido; redefinição explícita em vez de corrupção | Armazenamento relacional; migração verificada do formato antigo |
| M4 | Backup protegido por frase secreta; compartilhamento unidirecional; transferência segura na LAN | Um contêiner selado; sessão de transferência autenticada |
| M5 | Cartões bancários em uma seção Carteira separada | Armazenamentos por tipo de registro; chaves de backup aditivas |
| M6 | Registros de backup cripto na Carteira | Esquema cripto apenas de armazenamento |
| M7 | Passkeys sem extensão de navegador | Integração com o autenticador da plataforma |

---

## 8. Não objetivos em todos os marcos

- Sincronização em nuvem, cofre no lado do servidor ou recuperação de conta assistida por servidor.
- Alterar o formato da cifra do cofre ou rotacionar a chave do cofre como parte de um recurso.
- Armazenar cartões, backups cripto ou passkeys dentro do armazenamento de contas.
- Derrotar um processo vivo e totalmente comprometido (injeção, hooking durante uma operação criptográfica).
- Transferência por Bluetooth, relay em nuvem ou compartilhamento com múltiplos destinatários.
- Recuperar uma frase secreta de backup esquecida.
- Publicar identificadores de implementação, esquemas ou layouts de protocolo nestes documentos.

---

## 9. Como adicionar ou alterar um documento de marco

1. **Snapshot** — versão, status, dependências, o que desbloqueia.
2. **Objetivo** — a propriedade que o marco estabelece.
3. **Problema** — o que o estado anterior não conseguia garantir, descrito sem detalhes exploráveis.
4. **Design** — o modelo e as garantias, em nível de capacidade e não de implementação.
5. **Decisões e alternativas rejeitadas** — por que este design, e o que foi deliberadamente não construído.
6. **Componentes** — responsabilidades, não estrutura de código.
7. **Propriedades de segurança** — afirmações verificáveis de fora da implementação, incluindo casos negativos.
8. **Riscos** — exposição residual e itens em aberto.
9. **Proveniência** — uma linha dizendo que o resumo deriva do comportamento entregue, sem citar artefatos internos.

Antes de adicionar detalhes, aplique o [modelo de divulgação](../documentation-set.md). O teste para qualquer frase:

- Ela descreve *o que é garantido* ou *como é construído*? Apenas a primeira pertence aqui.
- Ela permitiria a um leitor atingir uma build específica de plataforma? Se sim, generalize para o nível de capacidade.
- Ela identifica um projeto, documento ou pessoa interna? Remova.
- É um valor de parâmetro, esquema, nome de chave ou campo de protocolo? Remova.
