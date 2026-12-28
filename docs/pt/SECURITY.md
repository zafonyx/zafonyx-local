# Política de segurança

Como relatar uma vulnerabilidade no Zafonyx Local, o que está no escopo e o que acontece depois
que você a relata.

| | |
|---|---|
| **Document status** | Public |
| **Aplica-se a** | Versões 2.0 até 2.4.1 |
| **Alternativa** | Se o canal privado estiver indisponível, abra uma issue mínima solicitando um contato privado, sem conter nenhum detalhe técnico |

---

## Relatando uma vulnerabilidade

Relate de forma privada por meio do **GitHub Private Vulnerability Reporting** neste repositório:

<https://github.com/zafonyx/zafonyx-local/security/advisories/new>

Esse canal é visível apenas para você e para os mantenedores. Não abra uma issue pública, um pull
request público ou uma publicação em redes sociais descrevendo uma suposta vulnerabilidade.

### O que incluir

- A plataforma e a versão do app em que você observou o problema.
- Uma descrição da propriedade de segurança afetada, não uma cadeia de exploração completa.
- Passos de reprodução suficientes para confirmarmos o comportamento.
- Se você compartilhou a descoberta com mais alguém.

### O que não incluir

- Conteúdo real de cofres, senhas, sementes de códigos de uso único, chaves privadas ou palavras de
  recuperação.
- Suas próprias credenciais de dispositivo ou uma cópia do seu cofre.
- Dados pessoais pertencentes a qualquer pessoa além de você.

Reproduza contra um cofre que você criou para testes. Se uma prova de conceito precisar de um
segredo, use um valor descartável.

---

## Escopo

**No escopo**

- Projeto criptográfico: custódia da chave do cofre, criptografia por segredo, derivação de chaves,
  o contêiner de backup selado.
- Dados locais em repouso: o armazenamento do cofre, o registro de wrap e qualquer coisa deixada em
  disco após bloqueio, redefinição ou desinstalação.
- Backup, restauração, compartilhamento unidirecional e transferência por LAN, incluindo downgrade
  de protocolo e replay.
- Tratamento de segredos no app em execução: buffers, área de transferência, logs, relatórios de
  falha, captura de tela.
- Tipos de entrada do cofre e o agente SSH: isolamento de campos, armazenamento de chaves privadas, restrição de hosts,
  aprovação por solicitação e limpeza da memória de trabalho.
- Preenchimento automático de senhas: correspondência de site e app, a cópia selada do Autofill da Apple e o comportamento
  do portão de bloqueio.
- O caminho do autenticador de plataforma de passkeys: armazenamento de credenciais, criação, asserção e o
  portão de presença do usuário.
- Qualquer coisa que permita a um processo em execução com o mesmo usuário obter o conteúdo do
  cofre sem presença do usuário, em uma plataforma onde o nível com suporte de hardware é
  declarado.

**Fora do escopo**

- Um sistema operacional comprometido, um dispositivo com root ou jailbreak com o app em execução,
  ou código injetado no app durante uma operação criptográfica. Este é um risco residual declarado,
  não um defeito — consulte [o modelo de ameaças](threat-model.md).
- Ataques físicos contra um dispositivo desbloqueado ou um dispositivo cuja credencial é conhecida.
- Incômodo de disponibilidade em uma LAN enquanto uma janela de pareamento está aberta, sem impacto
  na confidencialidade. Este é um risco aceito — consulte [questões em aberto](open-questions.md).
- Vulnerabilidades em bibliotecas de terceiros ou SDKs de plataforma. Relate essas upstream; avise-nos
  apenas se a forma como usamos a biblioteca criar um impacto separado.
- Funcionalidades ausentes, incluindo a ausência de sincronização em nuvem, recuperação de conta pelo fornecedor,
  preenchimento automático de formulários web no Windows ou aplicação de licença no lado do servidor. Essas ausências são
  deliberadas ou lacunas documentadas, não defeitos.
- Descobertas que exijam modificar o pacote do app, reassiná-lo ou desativar proteções do SO.

---

## Salvo-conduto

Não tomaremos medidas legais, e não o denunciaremos a uma plataforma, por pesquisa de segurança
que:

- permaneça dentro do escopo acima,
- use contas, dispositivos e cofres que você possui ou está autorizado a testar,
- evite violações de privacidade, destruição de dados e degradação de serviço,
- nos dê tempo razoável para corrigir o problema antes da divulgação pública, e
- não exfiltre dados além do mínimo necessário para demonstrar a descoberta.

Se você não tiver certeza se sua pesquisa se enquadra nesta declaração, pergunte primeiro pelo
canal privado.

---

## O que esperar

Metas, não compromissos contratuais. Ratificado em 2026-10-28; revisado anualmente.

| Etapa | Meta |
|-------|--------|
| Confirmar o recebimento do relato | 5 dias úteis |
| Avaliação inicial e severidade | 10 dias úteis |
| Plano de correção ou mitigação para um problema confirmado | 30 dias para severidade alta |
| Divulgação pública coordenada | Por acordo, normalmente 90 dias após o relato |

Avisaremos se uma meta não for cumprida, e por quê. Daremos crédito a você no aviso, a menos que
você nos peça para não fazê-lo.

Os avisos são publicados por meio do GitHub Security Advisories neste repositório, com um CVE
solicitado quando a descoberta justificar um.

## Sem bug bounty

Não há programa de recompensas pago no momento. Não queremos dar a entender que existe um. Relatos
continuam sendo bem-vindos, são lidos pelos mantenedores e recebem crédito.

---

## Versões suportadas

| Linha de versão | Status | Correções de segurança |
|--------------|--------|----------------|
| 2.4.x | Current | Sim |
| 2.3.x | Superseded | Apenas correções críticas, a nosso critério |
| 2.2.x e anteriores | End of life | Não |

Atualize pela loja da plataforma. Uma mudança na custódia de chaves reescreve o registro de wrap e
nunca o conteúdo do cofre, portanto a atualização não recriptografa nem arrisca entradas
existentes — consulte
[M2](milestones/m2-hardware-root-of-trust.md#36-caminho-de-atualização).
