# Zafonyx Local — Documentação Pública de Segurança

[Zafonyx Local](https://www.zafonyx.com) é um cofre local para dados de segurança no Windows, macOS,
iOS/iPadOS e Android. Logins, passkeys, chaves SSH, chaves de API e pares de chaves permanecem nos seus dispositivos.
Compartilhe-os entre dispositivos, exporte um backup selado e importe-o de volta. Não há cofre em nuvem e
não há sincronização em nuvem. Este repositório é a sua documentação pública de segurança: o que o produto protege, como ele
foi projetado para protegê-lo e o que ele não afirma.

| | |
|---|---|
| **Document status** | Public |
| **Aplica-se a** | Versões 2.0 até 2.4.1 (Shipped) e 2.5.0 (Planned) |
| **Público-alvo** | Revisores de segurança, equipes de compras, integradores, usuários |
| **Licença** | [CC BY-ND 4.0](../../LICENSE) |

---

## Avalie este produto em 30 minutos

Você não precisa de um NDA, de uma reunião comercial ou de um questionário para chegar a uma primeira impressão. Leia nesta
ordem e pare onde quer que seu padrão de revisão esteja satisfeito.

| Tempo | Leia | A pergunta que responde |
|------|------|-------------------------|
| 5 min | Esta página | O que é, e o que honestamente não é? |
| 10 min | [Criptografia](cryptography.md) | Quais primitivas, quais chaves, onde repousam, o que não está comprovado |
| 5 min | [Modelo de ameaças](threat-model.md) | Contra quem nos defendemos, e contra quem explicitamente não |
| 5 min | [Proteção de dados](data-protection.md) | O que pode sair do dispositivo (muito pouco) e sob controle de quem |
| 5 min | [Garantia](assurance.md) e [questões em aberto](open-questions.md) | O que é verificado, o que é apenas projetado, o que não está comprovado |

Em seguida, use o [FAQ empresarial](enterprise-faq.md) para mapear o acima em um questionário
de compras, e o [SECURITY.md](SECURITY.md) se estiver relatando uma vulnerabilidade.

---

## O que o produto é

- **Local-first.** O cofre, sua chave e seus dados permanecem nos seus dispositivos. Não há servidor que guarde
  o cofre ou sua chave, não há sistema de contas e não há sincronização em nuvem. A sincronização em rede
  local e o compartilhamento unidirecional movem dados apenas entre os seus próprios dispositivos; um backup selado pode ser exportado e
  importado pelo usuário.
- **Quatro plataformas** a partir de uma interface de usuário compartilhada: Windows, macOS, iOS/iPadOS e Android.
  Linux está planejado; não há cofre web, e nenhum está planejado para o curto prazo.
- **Gratuito com limites, desbloqueado uma vez.** O plano gratuito inclui todos os recursos com limites de itens e de transferências;
  uma compra única pelas lojas das plataformas — ou diretamente para a build de máquina única — remove os limites. Não há assinatura.
- **Shipped** até a 2.4.1: chave do cofre encapsulada por hardware liberada somente após presença do usuário,
  armazenamento relacional criptografado com migração verificada, contêiner de backup selado, sincronização local
  e compartilhamento unidirecional pós-quânticos autenticados, autenticador integrado, tipos de entrada do cofre (logins,
  chaves SSH, chaves de API e pares de chaves públicas/privadas), agente SSH no macOS e no Windows, preenchimento
  automático de senhas na Apple (Safari e apps do sistema) e no Android (Chrome testado), e passkeys como autenticador
  de plataforma. O Windows usa digitação automática dentro do app hoje; o preenchimento automático de formulários web
  aguarda uma extensão de navegador que ainda não foi lançada.
- **Planned**: uma seção Carteira para cartões bancários e registros de backup de criptomoedas (2.5.0).
  O material planejado é design, não comportamento entregue, e é rotulado como tal em todos os lugares em que aparece.

---

## Mapa da documentação

| Documento | Responde | Leia se você for |
|----------|---------|--------------------|
| [cryptography.md](cryptography.md) | Primitivas, parâmetros, hierarquia de chaves, níveis de custódia, identificadores de afirmações | Um criptógrafo ou um arquiteto de segurança |
| [threat-model.md](threat-model.md) | Ativos, adversários, fronteiras de confiança, risco residual | Fazendo uma avaliação de risco ou uma revisão de design |
| [data-protection.md](data-protection.md) | Inventário de dados, caminhos de saída, terceiros, retenção | Um responsável por privacidade, DPO ou revisor jurídico |
| [data-monitor.md](data-monitor.md) | Receita prática de captura de rede para comparar o tráfego observado com a afirmação | Quem quer verificar as saídas por conta própria |
| [assurance.md](assurance.md) | O que é verificado, como, e o que não é certificado | Auditando nossas afirmações em vez de lê-las |
| [enterprise-faq.md](enterprise-faq.md) | Respostas no formato de compras, lista de N/A, limite de NDA | Preenchendo um questionário de fornecedor |
| [glossary.md](glossary.md) | Todos os termos usados nestes documentos | Novo no produto ou no domínio |
| [milestones/00-overview.md](milestones/00-overview.md) | Arquitetura, dependências, invariantes transversais | Querendo o sistema inteiro em uma página |
| [milestones/](milestones/) m0–m7 | Um documento por marco: objetivo, problema, design, alternativas rejeitadas, propriedades, riscos | Revisando uma garantia específica |
| [open-questions.md](open-questions.md) | Decisões de escopo em aberto, limitações conhecidas, como ler uma afirmação | Decidindo até onde cada afirmação alcança |
| [SECURITY.md](SECURITY.md) | Como relatar uma vulnerabilidade | Um pesquisador, ou triando um achado |
| [documentation-set.md](documentation-set.md) | O modelo de divulgação: o que publicamos, o que retemos e por quê | Verificando se somos consistentes |

---

## O que publicamos e o que retemos

Estes documentos são escritos no nível que produtos comerciais de segurança normalmente publicam: o suficiente
para que um leitor julgue o design e decida se deve confiar nele, e não o suficiente para reimplementar
o produto ou direcionar um ataque a uma build específica.

**Publicado**: objetivos do produto, a propriedade de segurança que cada marco estabelece, modelo de ameaças,
escolhas de design e alternativas rejeitadas, primitivas criptográficas e as classes de parâmetros
que afetam garantias voltadas ao usuário, o nível de capacidade em que uma plataforma se apoia, garantias que
podem ser verificadas de fora da implementação, limitações conhecidas e o cronograma de lançamento.

**Retido**: detalhes de implementação por plataforma, layout do repositório, nomes de funções e módulos,
formatos de esquema e de transmissão, identificadores de pacotes e de lojas, limites exatos de ajuste e parâmetros
de custo, e qualquer credencial ou valor por dispositivo.

O modelo completo, incluindo o que está disponível sob um acordo escrito, está em
[documentation-set.md](documentation-set.md). Os valores de ajuste do produto são publicados como faixas ou como
declarações qualitativas. Constantes fixadas por um padrão publicado — um período padrão de código de uso único, um tamanho de chave de cifra — são publicadas exatamente, porque retê-las apenas obscureceria
um padrão já de domínio público.

---

## O que não afirmamos

Os revisores devem desconsiderar qualquer leitura mais forte do que esta lista:

- **Ainda não há auditoria de segurança ou certificação de terceiros.** Nenhuma validação SOC 2, ISO/IEC 27001, FIPS 140-3
  ou Common Criteria é mantida ou implícita. [Garantia](assurance.md) declara o que
  é e o que não é verificado.
- **Nenhuma proteção contra um sistema operacional comprometido**, nem contra código injetado no
  processo em execução durante uma operação criptográfica. O encapsulamento por hardware reforça cópias offline
  e a memória em repouso; não é um sandbox de runtime.
- **Sem cofre em nuvem, sem sincronização em nuvem, sem recuperação.** Não há cofre no lado do servidor, nem custódia de chaves,
  nem recuperação pelo fornecedor, nem forma de recuperar uma frase-senha de backup esquecida. A sincronização em rede local e
  o compartilhamento são dispositivo a dispositivo e exigem ação do usuário. Esta é uma propriedade de design, não um recurso ausente.
- **Sem cofre mantido por servidor, sem licença imposta por servidor.** Nenhum servidor detém dados do cofre,
  uma chave de custódia ou uma cópia do seu cofre. A loja da plataforma — ou, para a build de máquina única,
  o endpoint de direito do fornecedor — é consultada para confirmar uma compra; nenhuma das duas recebe dados do cofre.
- **Os marcos planejados são designs.** M5–M6 descrevem o escopo pretendido; não são comportamento
  entregue e não trazem garantia até serem lançados.

---

## Layout do repositório

```
README.md                 central de navegação do repositório (todos os idiomas)
SECURITY.md               central de navegação de segurança do repositório (todos os idiomas)
LICENSE                   CC BY-ND 4.0
Makefile                  ponto de entrada único para a verificação da documentação
docs/en/                  conjunto de documentos em inglês (esta árvore)
docs/en/README.md         esta página
docs/en/SECURITY.md       política de divulgação de vulnerabilidades em inglês
docs/en/documentation-set.md  modelo de divulgação e índice de marcos
docs/en/milestones/       um documento por marco, m0 a m7
docs/{locale}/            espelhos traduzidos desta árvore
tools/docs_check.py       portão de divulgação e consistência
tools/hooks/              hook commit-msg que rejeita um trailer de coautoria automatizado
.github/workflows/        executa o portão em cada push e pull request
```

O portão é executado no CI em cada push e pull request, de modo que um documento que saia do modelo
de divulgação — ou dois documentos que discordem — reprovam a build em vez de serem pegos na revisão. Ele
também varre o histórico de commits e rejeita um trailer de coautoria da ferramenta que escreve
commits, de modo que um agente nunca é creditado como colaborador deste repositório. Localmente, `make check`
executa a mesma coisa. `make self-test` prova que as regras ainda disparam.

O mesmo trailer é rejeitado antes de um commit existir pelo hook `commit-msg`. Ative-o uma vez por
clone:

```bash
git config core.hooksPath tools/hooks
```

Uma mensagem que carregue o trailer é recusada de imediato, de modo que não pode chegar ao histórico e não precisa
ser reescrita depois.

## Relatando uma vulnerabilidade

Não abra uma issue pública. Consulte o [SECURITY.md](SECURITY.md) para o canal privado, o escopo e
o que incluir. Nunca envie conteúdos reais de cofre, senhas, seeds ou chaves privadas.

## Licença

Estes documentos são licenciados sob [CC BY-ND 4.0](../../LICENSE): você pode redistribuí-los
sem modificações, com atribuição. O produto em si é proprietário.
