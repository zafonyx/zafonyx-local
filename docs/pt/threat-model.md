# Modelo de ameaças

Contra quem o Zafonyx Local se defende, quais ativos ele protege, onde ficam as fronteiras de confiança
e contra o que ele deliberadamente não se defende.

| | |
|---|---|
| **Document status** | Public |
| **Aplica-se a** | 2.0 até 2.4.1 (entregue); itens planejados marcados |
| **Identificadores de afirmação** | `THR-nn` |
| **Método** | Modelo baseado em ativos com categorias STRIDE por fronteira de confiança |

Este é um resumo escrito para revisão, não um substituto para a sua própria avaliação. Onde este
documento e as [questões em aberto](open-questions.md) divergirem, a limitação prevalece.

---

## 1. Ativos

| Ativo | Por que importa | Onde fica |
|-------|-----------------|-----------|
| Segredos do cofre | Senhas de login, sementes de autenticador, chaves privadas SSH, segredos de chave de API, chaves privadas de pares de chaves, chaves privadas de passkey, segredos de cartão (planejados), material de recuperação criptográfica (planejado) | Texto cifrado em disco; texto claro apenas em um buffer apagável enquanto revelado |
| Metadados do cofre | Nomes de categorias, títulos de entradas, notas, nomes de usuário, alvos de host, endpoints de API, chaves públicas, contagens | Confidencial, armazenado como metadados; selado dentro de um contêiner de backup |
| Chave do cofre | Uma chave de 32 bytes abre tudo | Nunca em repouso sem encapsulamento; liberada apenas após presença do usuário |
| Credencial do dispositivo | Desbloqueia o aplicativo; pode selar uma cópia do PIN | Nunca transmitida, nunca usada como credencial de transferência |
| Frase-senha de backup | A única chave para um contêiner que saiu do dispositivo | Conhecida apenas pelo usuário; sem custódia, sem recuperação |
| Token de pareamento | Carrega a entropia para uma sessão de transferência | Exibido localmente, nunca transmitido |
| Chaves privadas de passkey | Autenticação junto a relying parties | Texto cifrado em repouso; texto claro apenas durante a assinatura |
| Concessões do agente SSH | Aprovações memorizadas por um ciclo de vida do processo | Apenas em memória; descartadas quando o cofre é bloqueado ou o agente é desativado |
| Cópia local do preenchimento automático (Apple) | Campos de login que a extensão Autofill do sistema pode oferecer | Selada sob uma chave derivada por finalidade no dispositivo; limpa quando o cofre é bloqueado ou o preenchimento automático é desativado |
| Estado de direito de uso | Se as superfícies pagas estão desbloqueadas | Loja da plataforma, ou para a build de máquina única o serviço de pagamento do fornecedor; nunca dados do cofre |

**`THR-01`** A confidencialidade de um segredo abrange seus metadados. Um nome de categoria ou um título
de entrada é tratado como confidencial tanto quanto a senha ao lado dele.

---

## 2. Fronteiras de confiança

```
┌──────────────────────────────────────────────────────────┐
│ Dispositivo                                              │
│  ┌──────────────────────────┐   ┌─────────────────────┐  │
│  │ Processo do app          │   │ Fronteira de        │  │
│  │  chave do cofre (em mem.)│──►│ segurança           │  │
│  │  buffers apagáveis       │   │  chave de           │  │
│  └──────────────────────────┘   │  encapsulamento     │  │
│  ┌──────────────────────────┐   │  não exportável     │  │
│  │ Armazenamento local      │   └─────────────────────┘  │
│  │  texto cifrado · registro│                            │
│  │  de encapsulamento       │                            │
│  └──────────────────────────┘                            │
└──────────────────────────────────────────────────────────┘
            │                                   │
            │ rede não confiável                │ loja / serviço de pagamento
            ▼                                   ▼
   par de pareamento / observador da LAN   direito de compra
```

| Fronteira | Atravessá-la exige | O que uma falha expõe |
|-----------|--------------------|-----------------------|
| Usuário → app | Biometria do SO, credencial do dispositivo ou PIN do aplicativo | Cofre desbloqueado para aquela sessão |
| App → fronteira de segurança | Uma operação de chave que a fronteira executa, nunca exportação de chave | Nada: a chave de encapsulamento não pode ser lida |
| App → armazenamento local | Nada; qualquer coisa executando como o usuário pode ler arquivos | Apenas texto cifrado e o registro de encapsulamento |
| App → rede | Uma transferência explícita iniciada pelo usuário, ou a chamada de atualização, pedido ou direito da build de máquina única | Um payload selado e de uso único; uma consulta de versão ou direito, ou metadados de pedido |
| App → loja da plataforma ou serviço de pagamento | Uma compra ou restauração | Estado de direito de uso; nenhum dado do cofre |

---

## 3. Adversários e cobertura

| # | Adversário | Capacidade | Coberto? | Como |
|---|-----------|-----------|----------|-----|
| **`THR-02`** | Ladrão oportunista | Tem o dispositivo ou uma cópia da pasta de dados do app; sem credenciais | Sim, nos níveis A–C | O registro de encapsulamento não pode ser desencapsulado sem presença |
| **`THR-03`** | Malware como o usuário autenticado | Lê qualquer arquivo que o usuário possa ler; nunca abre a interface | Sim, nos níveis A–C | A liberação da chave exige um gesto que o malware não consegue forjar |
| **`THR-04`** | Atacante offline no nível de PIN do app | Copia o perfil e faz força bruta no PIN | **Parcialmente** | Apenas encapsulamento com custo de memória; um PIN curto é fraco. Declarado na configuração |
| **`THR-05`** | Observador da LAN durante pareamento ou transferência | Vê cada pacote | Sim | Handshake pós-quântico; cada corpo selado; token nunca transmitido |
| **`THR-06`** | Receptor malicioso de um compartilhamento | Tem um código de pareamento e PIN válidos | Sim | Unidirecional imposto pelo remetente; caminho de escrita recusado para a sessão |
| **`THR-07`** | Portador de um arquivo de backup roubado | Tem o contêiner, não a frase-senha | Sim, sujeito à entropia da frase-senha | Documento inteiro selado; nenhum metadado em claro; KDF limitado |
| **`THR-08`** | Par forçando uma troca mais fraca | Versão antiga do protocolo, mensagens reproduzidas | Sim | Verificação explícita de versão, sem fallback; reprodução recusada |
| **`THR-09`** | Processo do mesmo usuário durante uma operação criptográfica | Injeta ou intercepta enquanto o cofre está aberto | **Não** | Risco residual declarado; ver §5 |
| **`THR-10`** | Curioso por cima do ombro | Fotografa a tela | Parcialmente | Exibição mascarada, revelação sob demanda, captura de tela bloqueada onde o SO permite |
| **`THR-11`** | Observador da área de transferência e do histórico | Lê gerenciadores de área de transferência e o histórico do SO | Parcialmente | Caminho único de cópia, limpeza limitada por tipo, limpeza ao retornar ao app, chave de desativação da área de transferência; histórico da plataforma purgado onde permitido, e a entrega armada do Windows digita o segredo sem gravar na área de transferência |
| **`THR-12`** | SO ou hipervisor comprometido | Controle total da memória e de E/S | **Não** | Fora do escopo de qualquer design em nível de aplicação |
| **`THR-14`** | Processo local solicitando uma assinatura SSH | Roda como o usuário conectado; pede ao agente SSH para assinar | Sim, sujeito ao estado do cofre | O cofre precisa estar desbloqueado; cada solicitação pede aprovação no app e confirma a identidade com autenticação do SO/dispositivo onde disponível; aprovação memorizada fica apenas em memória até o bloqueio; hosts opcionais na entrada limitam quais servidores recebem a chave; a chave é usada apenas para assinar e limpa depois |
| **`THR-15`** | App ou site malicioso solicitando preenchimento automático de senhas | Apresenta uma identidade de site ou app ao provedor de preenchimento automático do sistema | Parcialmente | Apenas entradas de login com um site correspondente ou app vinculado são oferecidas; o provedor do sistema entrega o preenchimento; a presença do usuário é exigida; sem área de transferência; bloquear o cofre interrompe os preenchimentos; domínios web falsificados não são confiados sobre a allowlist do navegador, e sufixos públicos de múltiplos rótulos correspondem apenas por igualdade exata |

---

## 4. Resumo STRIDE

| Categoria | Exemplo contra este produto | Controle |
|-----------|------------------------------|----------|
| Spoofing | Um par falso respondendo a uma solicitação de pareamento | Token de pareamento mais PIN de sessão; toda rejeição parece idêntica ao par |
| Tampering | Alterar um cabeçalho de backup ou um corpo de transferência | Cabeçalho totalmente autenticado; cada direção com chave própria; qualquer alteração recusada |
| Repudiation | — | Não aplicável: nenhuma ação no lado do servidor que toque no cofre a repudiar |
| Information disclosure | Metadados em um backup; segredos em logs ou despejos de falha | Metadados selados junto com o conteúdo; buffers apenas de bytes; registro exclui conteúdos |
| Denial of service | Esgotar memória com um cabeçalho de KDF forjado; ocupar uma janela de pareamento | Parâmetros verificados quanto a limites antes do uso; ocupação aceita como incômodo de disponibilidade |
| Elevation of privilege | Ler o registro de encapsulamento para obter a chave; assinatura silenciosa de passkey | Chave de encapsulamento não exportável; barreira de presença; nenhum caminho de asserção silenciosa |

---

## 5. Risco residual

Aceito, documentado e não tratado como defeito. Cada um é declarado no produto onde um usuário
de outra forma assumiria o contrário.

| Risco | Alcance | Por que aceito |
|-------|---------|----------------|
| Um processo comprometido em execução pode interferir durante uma operação criptográfica | Todas as plataformas | O encapsulamento por hardware reforça cópias offline e memória em repouso, não um runtime observado por dentro; builds de release recusam iniciar com um depurador anexado, o que estreita mas não fecha essa via |
| O nível E (apenas PIN) resiste a ataque offline apenas pelo custo do KDF | Dispositivos sem hardware de segurança | A tela de configuração diz isso e recomenda um gesto do SO |
| Nenhum nível com suporte de chip no Linux (planejado) | Linux | Lacuna conhecida para a plataforma planejada; a afirmação de selagem por hardware tem escopo correspondente |
| A entropia da frase-senha de backup é responsabilidade do usuário | Backups em arquivo | Apenas um comprimento mínimo é imposto; não há medidor de força |
| Frase-senha de backup perdida é irrecuperável | Backups em arquivo | Por design: sem custódia, sem serviço de recuperação, sem back door |
| Perder uma chave vinculada ao hardware (Windows Hello removido, TPM limpo ou perfil movido) pode tornar o cofre impossível de abrir naquele PC | Plataformas vinculadas ao hardware | Restaure de um backup exportado ou sincronize de outro dispositivo; sem recuperação pelo fornecedor |
| Um host na mesma rede pode ocupar uma janela de pareamento | Transferência por LAN | Incômodo de disponibilidade; nenhum impacto na confidencialidade |
| Metadados ficam em texto claro em repouso no dispositivo | Armazenamento local | Mesmo modelo dos títulos de entrada; os segredos são o que é cifrado, e a fronteira do dispositivo é a fronteira |
| Um sistema operacional comprometido derrota tudo acima | Todas as plataformas | Nenhum controle em nível de aplicação sobrevive a isso |

**`THR-13`** Toda afirmação neste documento cobre dados em repouso e transporte de rede. Nenhuma afirmação
aqui sobrevive a um sistema operacional comprometido ou a um processo injetado em execução.

---

## 6. Cobertura por marco

| Marco | Ameaça fechada ou reduzida |
|-------|----------------------------|
| M0 | Linha de base: cofre local, cifragem por segredo, bloqueio por PIN |
| M1 | Tempo de vida de segredos em memória, exposição pela área de transferência, exposição por despejo de falha |
| M2 | Roubo de chave em nível de arquivo e malware do mesmo usuário sem presença (`THR-02`, `THR-03`) |
| M3 | Corrupção do documento inteiro e gravações parciais; integridade transacional |
| M4 | Confidencialidade de backup, confidencialidade de transferência, downgrade e reprodução (`THR-05`–`THR-08`) |
| 2.3.4 (entregue) | Preenchimento automático de senhas: ciclo de vida da cópia local, portão de bloqueio, correspondência de site e app |
| 2.3.8 (entregue) | Isolamento de campos dos tipos de entrada do cofre; armazenamento de chaves privadas SSH e aprovação de assinatura por solicitação (`THR-14`) |
| M7 (2.4.0) | Armazenamento de passkeys, chaves privadas criptografadas, asserção condicionada à presença |
| M5–M6 (planejado) | Isolamento de registros de carteira; segredos de cartão bancário e de recuperação cripto |

---

## 7. Como ler uma afirmação

- Uma afirmação nomeia a propriedade, não o mecanismo. Se você precisa do mecanismo para tomar uma decisão,
  isso é uma questão para um acordo escrito — ver [garantia](assurance.md#6-evidências-sob-nda).
- Se uma plataforma não é nomeada em uma afirmação, a afirmação não a cobre.
- "Selado por hardware" sempre significa o escopo de quatro plataformas em
  [criptografia §3](cryptography.md#3-níveis-de-custódia-de-chaves).
- Documentação que pareça afirmar mais do que esta seção permite deve ser reportada, não
  presumida como a leitura mais forte.

---

## 8. Proveniência

Consolida o material de ameaças publicado por marco — [M2 §2](milestones/m2-hardware-root-of-trust.md#2-problema),
[M4 §1](milestones/m4-zero-trust-transfer.md#1-objetivo), [M7](milestones/m7-passkeys.md),
[questões em aberto §4](open-questions.md#4-como-ler-uma-alegação-de-segurança-aqui)
— e os invariantes transversais em [00-overview §3](milestones/00-overview.md#3-invariantes-transversais).
Nenhum artefato interno de modelo de ameaças é citado ou reproduzido.
