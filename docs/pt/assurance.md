# Garantia

O que é verificado sobre o Zafonyx Local, como é verificado e o que não é verificado de forma alguma. Este
documento existe para que um revisor possa separar uma garantia testada de uma intenção projetada — e para que
as lacunas fiquem registradas em vez de serem descobertas em um questionário.

| | |
|---|---|
| **Document status** | Public |
| **Aplica-se a** | 2.0 até 2.4.1 (entregues); itens planejados marcados |
| **Identificadores de afirmação** | `ASR-nn` |
| **Leia junto com** | [questões em aberto](open-questions.md) para os limites de cada afirmação |

---

## 1. O que é verificado

Cada propriedade de segurança entregue é verificada por um teste que falha se a propriedade quebrar. As
propriedades em si estão listadas por marco; esta tabela indica como elas são verificadas.

| Propriedade | Verificação | Marco |
|----------|-------|-----------|
| Segredos são texto cifrado em repouso e só são decifrados na revelação | Ida e volta e inspeção em repouso | M0, M1 |
| Uma pasta de dados do aplicativo copiada não fornece a chave do cofre em uma plataforma com suporte de hardware | Tentativa de copiar e abrir em dispositivos reais | M2 |
| A liberação da chave exige presença; cancelar deixa o cofre bloqueado | Teste negativo por nível | M2 |
| Corrigir um empacotamento com falha nunca regera chaves nem deixa um cofre inacessível | Injeção de falha durante a atualização do empacotamento | M2 |
| A migração transporta todos os registros e exclui o formato antigo somente após verificação | Comparação de conteúdo completo e, em seguida, reversão em caso de falha injetada | M3 |
| Títulos duplicados e links órfãos são rejeitados pelo armazenamento | Tentativa a partir de todos os caminhos de escrita | M3 |
| Um contêiner abre apenas com a frase secreta correta e rejeita qualquer adulteração | Ida e volta, corrupção de um único bit do corpo e do cabeçalho | M4 |
| Uma transferência exige tanto o token de pareamento quanto o PIN da sessão | Testes negativos pareados: token certo/PIN errado, token errado/PIN certo | M4 |
| Um token errado e um PIN errado falham de forma idêntica | Comparação de comportamento observável | M4 |
| Uma versão antiga do protocolo é recusada antes da conexão | Tentativa de rebaixamento de versão | M4 |
| Um receptor não pode escrever no cofre do remetente | Tentativa de escrita durante uma sessão de compartilhamento | M4 |
| Códigos de uso único importados correspondem ao aplicativo de origem | Verificação cruzada com geradores de referência | M1 |
| Uma chave privada de passkey é texto cifrado em repouso e liberada apenas para assinatura após presença do usuário | Inspeção em repouso e teste negativo cancelando o prompt de presença | M7 |
| Uma asserção exige um gesto de presença do usuário; não há caminho de assinatura silenciosa | Tentativa de asserção sem gesto e com o cofre bloqueado | M7 |
| Passkeys fazem ida e volta por backup e transferência, recriptografadas; um par mais antigo recebe apenas senhas e códigos | Ida e volta e verificações de par entre versões | M7 |
| Tipos de entrada do cofre mantêm seus campos e segredos separados; apenas entradas de login são oferecidas pelo preenchimento automático e pela busca rápida | Ida e volta por tipo e verificações negativas de visibilidade | 2.3.8 |
| Chaves privadas SSH são texto cifrado em repouso e liberadas apenas para assinar após aprovação por solicitação; uma solicitação recusada, cancelada ou bloqueada não assina nada | Inspeção em repouso, testes negativos de aprovação e bloqueio, e testes de escopo de host | 2.3.8 |
| O preenchimento automático de senhas oferece apenas entradas de login correspondentes, exige um cofre desbloqueado e limpa a cópia do Autofill da Apple ao bloquear | Fixtures correspondentes, testes negativos do portão de bloqueio e inspeção da cópia em repouso | 2.3.4 |

**`ASR-01`** Uma propriedade de segurança só é tratada como entregue quando um teste pode falhar sobre ela. Propriedades
sem verificação executável são descritas como projetadas, não como garantidas.

**`ASR-02`** A custódia de chaves é verificada em hardware real para cada nível suportado, incluindo um dispositivo
sem chip de segurança, para que o caminho degradado seja exercitado em vez de presumido.

---

## 2. Como a verificação é feita

No nível que um revisor precisa, sem publicar um plano de testes que equivaleria a um mapa da
implementação:

- **Ida e volta e inspeção em repouso** para cada tipo de registro criptografado.
- **Testes negativos** para cada barreira: credencial errada, prompt cancelado, entrada adulterada,
  par rebaixado, mensagem reproduzida, solicitação de assinatura SSH recusada e solicitação de preenchimento automático com o cofre bloqueado.
- **Injeção de falha** nos dois pontos em que uma falha poderia perder dados: a atualização do empacotamento e a
  migração do armazenamento.
- **Testes de matriz de dispositivos** para os níveis de custódia, em hardware e em emuladores, incluindo o
  caminho sem chip.
- **Comparação comportamental** onde a garantia é sobre indistinguibilidade — um token errado
  deve parecer exatamente como um PIN errado para o par.
- **Verificações de plataforma e navegador** para criação e asserção de passkeys pelos provedores do sistema
  operacional suportados, em vez de apenas um relying party simulado.

**`ASR-03`** Os testes cobrem o caminho de falha, não apenas o caminho de sucesso. Uma garantia que só se mantém
quando nada dá errado não é uma garantia.

---

## 3. O que não é verificado

Declarado abertamente, porque um revisor descobrirá isso de qualquer forma e uma surpresa custa mais confiança
do que uma lacuna.

| Não feito | O que significa para você |
|----------|----------------------|
| **Nenhuma auditoria de segurança por terceiros** | Nenhuma empresa independente revisou este design ou implementação. Toda a garantia aqui é de primeira parte |
| **Nenhum relatório de teste de intrusão** | Nenhum existe para compartilhar, publicamente ou sob NDA |
| **Nenhuma certificação** | Nenhum SOC 2, ISO/IEC 27001, FIPS 140-3 ou Common Criteria. Qualquer certificado que você tenha visto para um produto de nome semelhante não é deste produto |
| **Nenhuma verificação formal** | O design é revisado e testado, não provado |
| **Nenhum bug bounty** | Relatórios são bem-vindos e creditados; nenhum é pago |
| **Nenhum SBOM publicado** | Ainda não produzido; disponível sob solicitação e planejado para publicação em uma versão futura |
| **Nenhuma alegação de build reproduzível** | Os builds de loja são distribuídos pelas lojas das plataformas; não alegamos um build verificável |
| **Nenhuma alegação de sandbox em tempo de execução** | Um processo injetado em execução está fora do escopo; veja o [modelo de ameaças](threat-model.md#5-risco-residual) |

**`ASR-04`** A ausência de uma auditoria é divulgada, não omitida por implicação. Onde uma garantia se baseia
apenas em testes de primeira parte, este documento o declara.

---

## 4. Distribuição e atualizações

**`ASR-05`** Os builds de loja são distribuídos pelas lojas das plataformas, que assinam e entregam as atualizações.
Não há canal de atualização por sideload para um build de loja. O build de máquina única é
distribuído diretamente e adicionalmente lê uma definição de atualização de `app.passwordsafevault.com`;
essa definição descreve a tela de atualização e não carrega dados do cofre — seu nome de servidor está listado
em [data-monitor §8](data-monitor.md#8-os-nomes-de-servidor-esperados-allow-list).

**`ASR-06`** Uma atualização preserva o cofre: a identidade do pacote é estável entre versões, e uma
mudança de custódia reescreve o registro de empacotamento em vez do conteúdo do cofre, de modo que a atualização não
recifra entradas nem invalida uma compra.

**`ASR-07`** As versões suportadas e sua política de correções estão listadas em [SECURITY.md](SECURITY.md).
Uma linha substituída recebe apenas correções críticas, a nosso critério; linhas em fim de vida não recebem nenhuma.

---

## 5. Tratamento de vulnerabilidades

Resumido de [SECURITY.md](SECURITY.md), que é a fonte autoritativa:

- Relato privado por meio do GitHub Private Vulnerability Reporting neste repositório.
- Metas: confirmar em até 5 dias úteis, avaliar em até 10, correção de alta severidade em até 30,
  divulgação coordenada normalmente 90 dias após o relato. Metas, não compromissos contratuais.
- Avisos publicados como GitHub Security Advisories, com um CVE solicitado quando cabível.
- Salvo-conduto para pesquisa de boa-fé dentro do escopo.

**`ASR-08`** Uma vulnerabilidade relatada que contradiz uma afirmação publicada é tratada como um defeito na
documentação assim como no código, e ambos são corrigidos.

---

## 6. Evidências sob NDA

Quando um engajamento genuinamente precisa de mais do que este repositório contém — detalhes por plataforma,
esquemas, layouts de transmissão, evidências de teste — isso é compartilhado sob um acordo escrito e nunca em um
repositório público. O que isso cobre e o que não cobre:

**Disponível sob um acordo escrito**

- Detalhes da implementação de custódia plataforma por plataforma e o nível que cada classe de dispositivo recebe.
- Evidências de teste para as propriedades da §1, e a matriz de dispositivos utilizada.
- Documentação de esquema e formato de transmissão, para um integrador que precise interoperar.
- Apresentação da arquitetura com os mantenedores.
- Lista atual de problemas conhecidos e status de remediação.

**Não disponível sob nenhum acordo**

- A chave do cofre, os dados de um cliente ou qualquer valor por dispositivo.
- Opiniões de auditoria que não existem. Um NDA não cria evidências.
- Uma declaração de conformidade contra a qual não fomos avaliados.

**`ASR-09`** Nada é retido para proteger a reputação do produto. É retido para
evitar publicar um mapa de ataque. Qualquer coisa material para uma decisão de confiança já está neste
repositório.

---

## 7. Rastreabilidade

As afirmações carregam identificadores para que um revisor possa citá-las, e para que este repositório possa se verificar:

| Prefixo | Documento |
|--------|----------|
| `CRY-nn` | [criptografia](cryptography.md) |
| `THR-nn` | [modelo de ameaças](threat-model.md) |
| `DAT-nn` | [proteção de dados](data-protection.md) |
| `ASR-nn` | este documento |

**`ASR-10`** Cada identificador é definido exatamente uma vez e toda referência a um resolve. A
verificação é automatizada e roda em CI a cada push e pull request: ela falha em um identificador pendente ou
duplicado, um link ou âncora quebrado, uma tabela de versões inconsistente, um documento que sai do modelo de
divulgação, um conjunto de documentos reduzido que de outra forma faria a verificação passar
vacuamente, ou um commit que credita uma ferramenta automatizada como coautora.

---

## 8. Proveniência

Construído a partir das listas de propriedades e seções de risco do
[M0](milestones/m0-foundation.md#7-security-properties) ao
[M4](milestones/m4-zero-trust-transfer.md#6-security-properties), das propriedades de passkey em
[M7 §6](milestones/m7-passkeys.md#6-security-properties), das verificações entregues nas versões 2.3.4–2.3.8 para o
preenchimento automático de senhas, os tipos de entrada do cofre e o agente SSH, das regras de compatibilidade em
[questões em aberto §3](open-questions.md#3-regras-de-compatibilidade-e-atualização) e do
[SECURITY.md](SECURITY.md). Nenhum plano de teste interno, rastreador de defeitos ou registro de engajamento é
reproduzido.
