# Questões em aberto e limitações conhecidas

Decisões que ainda estão em aberto no design publicado, e os limites do produto entregue que usuários e integradores devem conhecer. Nada aqui impede a leitura dos marcos.

| | |
|---|---|
| | | | **Document status** | Public |
| **Aplica-se a** | 2.0 até 2.3.5 (entregue); decisões em aberto dizem respeito a 2.4.0 até 2.6.0 |
| **Usar com** | [garantia](assurance.md) e o [modelo de ameaças](threat-model.md) |

---

## 1. Decisões de escopo em aberto

| # | Questão | Por que importa | Tendência atual |
|---|----------|----------------|-----------------|
| Q1 | Uma passkey fica em seu próprio armazenamento ou vinculada a uma entrada de conta? | Uma decisão de esquema é cara de reverter e afeta backup e mesclagem. | Um armazenamento separado de passkeys, uma lista de passkeys no payload de backup e um vínculo opcional não secreto a uma entrada de conta. Vincular passkeys a entradas de conta conflita com a invariante de um tipo de registro por armazenamento. |
| Q2 | Quais plataformas estão no escopo da primeira versão com passkeys? | O trabalho de integração com o sistema operacional difere muito por plataforma. | Windows e macOS primeiro; mobile em seguida; Linux apenas por meio de uma ponte local opcional, e somente quando a plataforma a fornecer. |
| Q3 | Um backend de chaves com respaldo de hardware está no escopo para Linux? | Sem ele, a alegação de "chave selada por hardware" cobre apenas Windows, macOS, iOS, visionOS e Android. | Indefinido. Até então, uma build para Linux dependeria do armazenamento seguro do SO e diria isso. |
| Q4 | Como um usuário recupera um PIN esquecido em uma máquina sem gesto do SO e sem cópia do PIN selada por hardware? | Esses usuários atualmente não têm caminho de redefinição. | Um caminho de recuperação assistida por par é uma opção; a alternativa é declarar claramente que a recuperação não está disponível. |
| Q5 | Registros de conta precisam de um identificador estável? | Cartões, itens de autenticador, registros de cripto e passkeys já têm seus próprios identificadores. Contas ainda são endereçadas por categoria e título. | Adiado até que um recurso precise de vínculos entre registros ou de tratamento de conflitos mais refinado. |
| Q6 | A ponte local e a extensão de navegador algum dia serão construídas para passkeys? | Isso adiciona um serviço de loopback e manutenção por navegador. | Apenas como alternativa caso o autenticador da plataforma não consiga cobrir um navegador ou SO suportado. |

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
| O PIN de bloqueio do dispositivo não é uma credencial de transferência | O compartilhamento usa um PIN por sessão exibido no dispositivo remetente. Um receptor nunca precisa do PIN do dispositivo do remetente. |

---

## 3. Regras de compatibilidade e atualização

- **Clientes mais antigos ignoram listas de registros mais novas.** Uma build anterior a um tipo de registro mescla o que entende e deixa o restante intacto. Os usuários devem atualizar todos os dispositivos pareados antes de depender de um novo tipo de registro.
- **Contêineres de backup legados são recusados, não lidos.** Formatos anteriores não atendiam ao padrão atual de confidencialidade; manter um leitor manteria essa fraqueza alcançável.
- **Versões de protocolo são controladas.** Um par que não anuncia o protocolo de transferência atual é recusado antes de conectar. Não há caminho de downgrade.
- **Um cofre corrompido ou que não abre nunca gera uma nova chave.** O aplicativo permanece bloqueado e oferece uma redefinição explícita e confirmada.
- **O texto cifrado do cofre é estável entre atualizações.** Uma mudança na custódia de chaves reescreve o registro de envelope, não o conteúdo do cofre.

---

## 4. Como ler uma alegação de segurança aqui

As alegações nestes documentos dizem respeito a **dados em repouso e transporte de rede**. Quando um documento diz que a chave é selada por hardware, significa que um atacante que copia o disco ou a pasta de dados do aplicativo não consegue desembrulhá-la sem o gesto do usuário. Não significa que o processo em execução é imune à inspeção, e não cobre um sistema operacional comprometido.

Quando uma limitação acima se aplica a uma alegação, a limitação prevalece. Relate a documentação que contradiz esta seção em vez de assumir a leitura mais forte.
