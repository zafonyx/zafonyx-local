# FAQ Empresarial

Respostas no formato de procurement para um comprador comercial. Cada resposta é curta e aponta para o
documento que carrega o detalhe, para que um questionário possa ser preenchido sem uma call de vendas e
sem um NDA.

| | |
|---|---|
| **Document status** | Public |
| **Aplica-se a** | 2.0 até 2.4.1 (Shipped); itens planejados marcados |
| **Usar com** | [criptografia](cryptography.md), [modelo de ameaças](threat-model.md), [proteção de dados](data-protection.md), [garantia](assurance.md) |

---

## 1. Comece aqui: que tipo de produto é este

A maioria dos questionários de fornecedores pressupõe um serviço. Este é um aplicativo local, o que torna um grande
bloco de perguntas padrão inaplicável em vez de respondido.

| Pergunta | Resposta |
|----------|--------|
| Onde os dados do cliente são hospedados? | No próprio dispositivo do cliente. Nenhum serviço armazena dados do cofre — `DAT-01` |
| Quais regiões processam dados do cliente? | Nenhuma região processa dados do cofre; eles não saem do dispositivo. A build de máquina única registra um pedido e um direito com o serviço de pagamento do fornecedor |
| Quem são os subprocessadores? | Nenhum para o conteúdo do cofre. As lojas de plataforma processam compras, ou para a build de máquina única o serviço de pagamento do fornecedor o faz; um relator de falhas opcional recebe apenas dados de falha — `DAT-08`, `DAT-11` |
| Qual é o período de retenção de dados? | O que o cliente mantiver localmente. Não existe cópia no lado do servidor de dados do cofre — `DAT-09` |
| Vocês conseguem acessar nosso cofre? | Não. A chave do cofre nunca sai do dispositivo — `CRY-01` |
| Vocês conseguem produzir dados sob uma requisição legal? | Não detemos dados de cofre a produzir. Isso é declarado como fato estrutural, não como promessa de política — `DAT-01` |
| Qual é o RTO/RPO para uma indisponibilidade de serviço? | Não aplicável: não há serviço cuja indisponibilidade afete o cofre. A disponibilidade é limitada pelo dispositivo |

**Se uma linha do questionário não puder ser respondida com "não aplicável", diga isso por escrito em vez de
adivinhar.** Uma resposta errada em um formulário de fornecedor é pior do que uma lacuna.

---

## 2. Implantação e plataformas

| Pergunta | Resposta |
|----------|--------|
| Quais plataformas? | Windows, macOS, iOS/iPadOS e Android, a partir de uma interface compartilhada. Linux está planejado; não há cofre web, e nenhum está planejado para o curto prazo |
| Existe um agente, uma extensão de navegador ou um serviço em segundo plano? | Nenhum componente de servidor que vocês operem e nenhuma extensão de navegador obrigatória. No macOS e no Windows, o app inclui um agente SSH que assina através do cofre após aprovação por solicitação. O preenchimento automático de senhas usa o provedor do SO na Apple e no Android; no Windows, os campos da entrada são preparados para uma extensão de navegador que ainda não foi lançada, e a digitação automática dentro do app está disponível hoje |
| Como é implantado em uma empresa? | Instalação por dispositivo através da distribuição normal de aplicativos da plataforma. Não há build específico para MDM; aplica-se o gerenciamento padrão da plataforma |
| Exige uma conta? | Não. Não há sistema de contas; o cofre abre diretamente, e o Perfil é informações locais de uso mais Restaurar compras — `DAT-07` |
| Funciona offline? | Totalmente, incluindo o desbloqueio pago assim que o direito tiver sido verificado — pela loja de plataforma, ou para a build de máquina única por uma verificação anterior contra o endpoint de direito do fornecedor |
| Existe um console de administração? | Não, e nenhum está planejado. Não há um local central onde existam dados de cofre ou listas de usuários |
| Como as atualizações são entregues? | Através das lojas de plataforma, que as assinam — `ASR-05`. A build de máquina única adicionalmente lê uma definição de atualização do endpoint de atualização do fornecedor |
| Podemos fixar uma versão? | Conforme a capacidade de gerenciamento de aplicativos da sua plataforma; uma linha substituída recebe apenas correções críticas |

---

## 3. Criptografia

| Pergunta | Resposta |
|----------|--------|
| O que protege os segredos em repouso? | AES-256-GCM, por segredo, nonce novo a cada vez — incluindo chaves privadas SSH, segredos de chave de API e chaves privadas de pares de chaves — `CRY-04` |
| Onde fica a chave do cofre? | Nunca em repouso sem encapsulamento; encapsulada por uma chave não exportável no chip de segurança do dispositivo ou no keystore do SO — `CRY-01`, `CRY-13` |
| A chave é liberada sem ação do usuário? | Não, nas camadas com suporte de chip. A presença é exigida uma vez por inicialização do aplicativo — `CRY-13` |
| É pós-quântico? | O handshake de transferência usa ML-KEM-768, efêmero por sessão — `CRY-06`. A cifra simétrica do cofre não é afetada por essa classe de ataque |
| Qual KDF protege um arquivo de backup? | Argon2id, memory-hard, parâmetros carregados no contêiner e verificados quanto a limites antes do uso — `CRY-05` |
| É validado pelo FIPS? | Não. Padrões nomeados são seguidos; nenhuma validação é alegada — [garantia §3](assurance.md#3-o-que-não-é-verificado) |
| Vocês conseguem regerar a chave do nosso cofre? | Não. A chave do cofre é de longa duração por design e não existe custódia — `CRY-02` |
| O que acontece se deixarmos um dispositivo cair no lago? | Os dados se foram. Não há caminho de recuperação, por design |

---

## 4. Controle de acesso e autenticação

| Pergunta | Resposta |
|----------|--------|
| Como os usuários se autenticam no cofre? | Biometria do SO, credencial do dispositivo ou um PIN do aplicativo, dependendo da camada que o dispositivo suporta |
| SSO ou SAML estão disponíveis? | Não. Não operamos nenhum serviço de identidade, e não há identidade central a afirmar |
| MFA está disponível? | O cofre não tem login remoto baseado em senha a proteger. O portão de presença é o controle; códigos baseados em tempo existem para as próprias contas do usuário, não para o nosso produto |
| Como a separação de privilégios é tratada? | O aplicativo roda como o usuário; a separação é entre o usuário e a fronteira do chip de segurança, não entre papéis do aplicativo — [modelo de ameaças §2](threat-model.md#2-fronteiras-de-confiança) |
| Como as chaves SSH são usadas? | Armazenadas como entradas de chave SSH do cofre. No macOS e no Windows, o agente SSH opcional assina com elas após aprovação por solicitação e limpa a chave da memória de trabalho; hosts na entrada limitam quais servidores recebem essa chave. O iOS e o Android armazenam entradas de chave SSH mas não executam o agente |
| O que acontece após tentativas repetidas de PIN com falha? | Um número limitado de falhas aciona um cooldown, e uma camada com suporte de chip também atinge o limite de tentativas do hardware. Os limites exatos são omitidos — veja o [modelo de divulgação](documentation-set.md#modelo-de-divulgação) |

---

## 5. Proteção de dados e privacidade

| Pergunta | Resposta |
|----------|--------|
| Quais dados pessoais vocês coletam? | Nenhum através do produto. Sem telemetria, sem analytics, sem identificadores de publicidade — `DAT-03` |
| Existe telemetria que precisamos desativar? | Não há analytics do produto. O relatório de falhas está ativado por padrão e pode ser desligado nas Configurações; ele exclui dados do cofre — `DAT-04` |
| Como os dados são criptografados em trânsito? | Os payloads de transferência são selados sob uma sessão pós-quântica autenticada — `CRY-07` |
| Como os dados são criptografados em repouso? | Criptografia autenticada por segredo, além de um armazenamento relacional criptografado — `CRY-04`, `CRY-11` |
| Vocês suportam requisitos de residência de dados? | Não há dados do cofre em um servidor a colocar em uma região. Registros de pedido e direito da build de máquina única ficam com o serviço de pagamento |
| Como excluímos nossos dados? | Localmente: exclua registros, execute a redefinição explícita ou remova os dados do aplicativo. Uma desinstalação pode deixar dados do aplicativo em algumas plataformas, então redefina primeiro — `DAT-09` |
| Vocês estão em conformidade com o GDPR? | Não fazemos alegações de conformidade em público. A arquitetura minimiza dados pessoais a quase zero; avalie isso em relação ao seu próprio regime — [proteção de dados §7](data-protection.md#7-postura-de-conformidade-declarada-claramente) |

---

## 6. Gestão de vulnerabilidades e garantia

| Pergunta | Resposta |
|----------|--------|
| Vocês têm uma política de divulgação? | Sim — [SECURITY.md](SECURITY.md), alinhada com ISO/IEC 29147 e ISO/IEC 30111 |
| Com que rapidez vocês confirmam um relatório? | Meta de 5 dias úteis; avaliação em 10; correção de alta severidade em 30. Metas, não compromissos — [garantia §5](assurance.md#5-tratamento-de-vulnerabilidades) |
| Vocês são auditados? | Ainda não. Sem SOC 2, sem ISO/IEC 27001, sem relatório de teste de intrusão — `ASR-04` |
| Vocês têm um bug bounty? | Não, e nenhum está implícito |
| Podemos ver seu SBOM? | Ainda não publicado; disponível sob solicitação, publicação planejada — [garantia §3](assurance.md#3-o-que-não-é-verificado) |
| Vocês executam um ciclo de vida de desenvolvimento seguro? | O desenvolvimento segue o vocabulário do NIST SP 800-218; nenhuma certificação é alegada e nenhum processo de exceção é publicado |
| O que acontece quando uma descoberta contradiz uma alegação publicada? | A documentação é corrigida junto com o código — `ASR-08` |

---

## 7. O que responderemos e o que não responderemos publicamente

**Responderemos publicamente, nestes documentos**: primitivas e parâmetros em nível de classe, camadas de
custódia de chaves, cobertura de ameaças, caminhos de saída, terceiros, risco residual, status de release.

**Responderemos sob um acordo escrito** — veja
[garantia §6](assurance.md#6-evidências-sob-nda): detalhe de custódia por plataforma, evidências de teste,
esquemas e formatos de transmissão para um integrador, apresentação da arquitetura, lista atual de problemas conhecidos.

**Não responderemos de forma alguma**: qualquer coisa que permita a um leitor direcionar um build específico, e qualquer
declaração de conformidade contra a qual não tenhamos sido avaliados.

---

## 8. Comercial e ciclo de vida

| Pergunta | Resposta |
|----------|--------|
| Modelo de licenciamento | Plano gratuito com limites de itens e de transferências; uma compra única pelas lojas de plataforma, ou diretamente para a build de máquina única, desbloqueia contagens e transferências ilimitadas e é restaurada entre reinstalações. Sem assinatura |
| A licença é aplicada do lado do servidor? | Não. O direito é verificado com a loja de plataforma, ou para a build de máquina única contra o endpoint de direito do fornecedor; o cofre em si nunca depende de essa verificação ser bem-sucedida |
| Qual é o canal de suporte? | O issue tracker público deste repositório para dúvidas de documentação; o canal privado em [SECURITY.md](SECURITY.md) para vulnerabilidades |
| Qual é o roadmap? | 2.3.4 preenchimento automático de senhas, 2.3.8 tipos de entrada do cofre e agente SSH, e 2.4.0 passkeys (todos Shipped); 2.5.0 cartões bancários de carteira e registros de backup de criptomoedas (Planned) — veja [marcos](milestones/00-overview.md) |
| O que acontece se o fornecedor desaparecer? | O cofre é local e o formato é documentado em nível de design; os contêineres de backup são autocontidos. A legibilidade de longo prazo depende de o formato do texto cifrado permanecer estável, e para um desbloqueio pago da disponibilidade da loja ou de um direito já verificado — `CRY-02` |

---

## 9. Proveniência

As respostas consolidam [criptografia](cryptography.md), [modelo de ameaças](threat-model.md),
[proteção de dados](data-protection.md), [garantia](assurance.md) e os documentos de marcos.
Nenhum material de vendas, contrato ou resposta de questionário interno é reproduzido.
