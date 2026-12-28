# Questões em aberto e limitações conhecidas

Decisões que ainda estão em aberto no design publicado, e os limites do produto entregue que usuários e integradores devem conhecer. Nada aqui impede a leitura dos marcos.

| | |
|---|---|
| **Document status** | Public |
| **Aplica-se a** | 2.0 até 2.4.1 (entregue); decisões em aberto dizem respeito a 2.5.0 |
| **Usar com** | [garantia](assurance.md) e o [modelo de ameaças](threat-model.md) |

---

## 1. Decisões de escopo em aberto

| # | Questão | Por que importa | Tendência atual |
|---|----------|----------------|-----------------|
| Q3 | Um backend de chaves com respaldo de hardware está no escopo para Linux? | Sem ele, a alegação de "chave selada por hardware" cobre apenas Windows, macOS, iOS e Android. | Indefinido. Até então, uma build para Linux dependeria do armazenamento seguro do SO e diria isso. |
| Q4 | Como um usuário recupera um PIN esquecido em uma máquina sem gesto do SO e sem cópia do PIN selada por hardware? | Esses usuários atualmente não têm caminho de redefinição. | Um caminho de recuperação assistida por par é uma opção; a alternativa é declarar claramente que a recuperação não está disponível. |
| Q5 | Registros de conta precisam de um identificador estável? | Cartões, itens de autenticador, registros de cripto e passkeys já têm seus próprios identificadores. Contas ainda são endereçadas por categoria e título. | Adiado até que um recurso precise de vínculos entre registros ou de tratamento de conflitos mais refinado. |

As questões anteriores sobre passkeys foram resolvidas pela versão 2.4.0: uma passkey fica em seu próprio armazenamento
com um vínculo opcional não secreto a uma entrada de conta; a integração com autenticador de plataforma cobre
Windows 11 22H2+, macOS 14+, iOS/iPadOS 17+ e Android 14+; e um daemon WebAuthn local e uma extensão de
navegador não foram construídos — o provedor de credenciais do sistema operacional é o único caminho.

---

## 2. Limitações conhecidas

| Limitação | O que significa na prática |
|------------|---------------------------|
| Sem chave selada por hardware no Linux (planejado) | O Linux ainda não é suportado. Quando for lançado, a chave do cofre será protegida apenas pelo armazenamento seguro do SO, então uma pasta de dados do aplicativo copiada não ficará inutilizável para o mesmo usuário ali, diferentemente das plataformas com respaldo de hardware. |
| O envelope somente com PIN pode ser atacado offline | Usado apenas em dispositivos sem hardware de segurança. Um PIN curto é fraco sob ataque offline; a tela de configuração diz isso. |
| Um processo ativo e já comprometido está fora do escopo | O envelopamento por hardware protege cópias offline e a memória em repouso. Ele não derrota injeção de código ou hooking durante uma operação criptográfica. |
| A entropia da frase-senha de backup é responsabilidade do usuário | Apenas um comprimento mínimo é imposto. Uma frase-senha fraca enfraquece o contêiner independentemente do KDF. |
| Sem recuperação para uma frase-senha de backup perdida | Por design. Não há custódia, nem servidor, nem back door. |
| Um host na mesma rede pode esgotar uma janela de pareamento com requisições falsas | Incômodo de disponibilidade enquanto um código de pareamento é exibido; sem efeito sobre a confidencialidade. |
| Assinatura silenciosa é impossível por design | Asserções de passkey exigem um gesto de presença do usuário, então um processo em segundo plano não pode atestar em nome do usuário. |
| O provedor de passkeys tem um piso de SO | A integração com autenticador de plataforma exige Windows 11 22H2, macOS 14, iOS/iPadOS 17 ou Android 14. Builds mais antigas de Android e Windows 10 ainda armazenam e sincronizam passkeys sem atuar como provedor; a build planejada para Linux apenas armazena e sincroniza. |
| A cobertura de navegadores para passkeys difere | No macOS, o Safari cria novas passkeys; o Chrome pode usar passkeys já salvas; o Edge e o Firefox não conseguem criar novas passkeys. No Windows 11 22H2+, o Chrome e o Edge podem criar e usar passkeys; outros navegadores não são listados. No Android 14+, apps e o Chrome podem criar e usar passkeys; outros navegadores não são listados. |
| A cobertura do preenchimento automático de senhas difere | Na Apple, o preenchimento em navegadores é apenas o Safari; outros navegadores ainda não são suportados. No Android, o Chrome é o navegador testado e apps vinculados podem ser oferecidos; outros navegadores não são listados. No Windows, o preenchimento automático de formulários web não está nesta build porque a extensão de navegador ainda não foi lançada; use a digitação automática dentro do app hoje. O preenchimento automático de códigos de verificação não está incluído. |
| O agente SSH roda apenas no desktop | O agente SSH é distribuído no macOS e no Windows. O iOS e o Android armazenam entradas de chave SSH mas não executam o agente. |
| Perder uma chave vinculada ao hardware pode deixar um dispositivo inutilizável | Se o Windows Hello for removido, o TPM limpo ou o perfil movido, o cofre pode não abrir naquele PC; restaure de um backup exportado ou sincronize de outro dispositivo. Não há recuperação pelo fornecedor. |
| A attestation de passkey é `none` | O registro não prova qual autenticador criou a credencial; um relying party que exige attestation não é suportado. |
| O PIN de bloqueio do dispositivo não é uma credencial de transferência | O compartilhamento usa um PIN por sessão exibido no dispositivo remetente. Um receptor nunca precisa do PIN do dispositivo do remetente. |

---

## 3. Regras de compatibilidade e atualização

- **Clientes mais antigos ignoram listas de registros mais novas.** Uma build anterior a um tipo de registro mescla o que entende e deixa o restante intacto. Os usuários devem atualizar todos os dispositivos pareados antes de depender de um novo tipo de registro.
- **Passkeys chegam apenas a um par na 2.4.0 ou posterior.** Um remetente omite passkeys para um par mais antigo, que ainda recebe senhas e itens de autenticador e continua a sincronizá-los.
- **Os tipos de entrada do cofre chegam a um par na 2.3.8 ou posterior.** Uma build anterior aos tipos de entrada preserva um tipo desconhecido de um par mais novo e nunca o trata como login; atualize os dispositivos pareados antes de depender de entradas de chave SSH, chave de API ou par de chaves.
- **Contêineres de backup legados são recusados, não lidos.** Formatos anteriores não atendiam ao padrão atual de confidencialidade; manter um leitor manteria essa fraqueza alcançável.
- **Versões de protocolo são controladas.** Um par que não anuncia o protocolo de transferência atual é recusado antes de conectar. Não há caminho de downgrade.
- **Um cofre corrompido ou que não abre nunca gera uma nova chave.** O aplicativo permanece bloqueado e oferece uma redefinição explícita e confirmada.
- **O texto cifrado do cofre é estável entre atualizações.** Uma mudança na custódia de chaves reescreve o registro de envelope, não o conteúdo do cofre.

---

## 4. Como ler uma alegação de segurança aqui

As alegações nestes documentos dizem respeito a **dados em repouso e transporte de rede**. Quando um documento diz que a chave é selada por hardware, significa que um atacante que copia o disco ou a pasta de dados do aplicativo não consegue desembrulhá-la sem o gesto do usuário. Não significa que o processo em execução é imune à inspeção, e não cobre um sistema operacional comprometido.

Quando uma limitação acima se aplica a uma alegação, a limitação prevalece. Relate a documentação que contradiz esta seção em vez de assumir a leitura mais forte.
