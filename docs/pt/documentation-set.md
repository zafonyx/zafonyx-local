# Zafonyx Local — conjunto de documentação

Documentação técnica pública do **Zafonyx Local**, um cofre local para dados de segurança. Logins,
passkeys, chaves SSH, chaves de API e pares de chaves permanecem nos dispositivos do usuário; a sincronização e o compartilhamento unidirecional
rodam pela rede local, e a exportação e importação de backup movem um contêiner selado. Este conjunto
descreve a arquitetura de segurança que o produto alcançou, as garantias que ele pretende oferecer
e os marcos que ainda restam.

| | |
|---|---|
| **Document status** | Public |
| **Abrange** | Versões 2.0 a 2.4.1 (lançadas) e 2.5.0 (planejadas) |
| **Público** | Usuários, revisores de segurança, integradores, clientes em potencial |
| **Não é** | Um guia de implementação, um relatório de auditoria ou um substituto para sua própria avaliação de ameaças |

Novo no conjunto? Comece pela [página inicial do locale](README.md) para o caminho de avaliação
de 30 minutos, ou por [00-overview](milestones/00-overview.md) para toda a arquitetura em uma página.

---

## O conjunto de documentos

| Documento | O que cobre |
|----------|----------------|
| [cryptography](cryptography.md) | Primitivas, hierarquia de chaves, níveis de custódia, política de parâmetros, o que não é alegado |
| [threat-model](threat-model.md) | Ativos, adversários, fronteiras de confiança, resumo STRIDE, risco residual |
| [data-protection](data-protection.md) | Inventário de dados, caminhos de saída, terceiros, retenção, exclusão |
| [assurance](assurance.md) | O que é verificado, como, o que não é certificado, evidências sob NDA |
| [data-monitor](data-monitor.md) | Receita prática para macOS e Windows de como observar o tráfego de rede do próprio aplicativo e compará-lo com a afirmação |
| [enterprise-faq](enterprise-faq.md) | Respostas no formato de aquisição, a lista de não aplicável, a fronteira do NDA |
| [glossary](glossary.md) | Todo termo usado aqui, definido uma vez |
| [open-questions](open-questions.md) | Decisões de escopo em aberto, limitações conhecidas, como ler uma alegação |
| [milestones/00-overview](milestones/00-overview.md) | Arquitetura, dependências, invariantes transversais |
| [milestones/](milestones/) m0–m7 | Um documento por marco |

Três destes são as respostas de nível superior que um revisor comercial geralmente precisa primeiro:
**cryptography** (o design é sólido), **data-protection** (o que sai do dispositivo) e
**assurance** (quem verificou e o que acontece quando alguém relata uma falha).

---

## Modelo de divulgação

Estes documentos seguem o nível de divulgação que produtos de segurança comerciais normalmente usam para material
público: o suficiente para um leitor, um revisor ou um cliente em potencial julgar o design, e não
o suficiente para escrever o software ou direcionar um ataque a uma build específica.

**Publicado**

- Objetivos do produto e a propriedade de segurança que cada marco estabelece.
- Modelo de ameaças, design escolhido e alternativas rejeitadas.
- Primitivas criptográficas e parâmetros que afetam garantias voltadas ao usuário.
- Em qual classe de capacidade de hardware ou SO uma plataforma se apoia, no nível de capacidade.
- Garantias que podem ser verificadas de fora da implementação.
- Limitações conhecidas e risco residual.
- Cronograma de lançamento e dependências entre marcos.

**Retido**

- Detalhe de implementação por plataforma: escolhas de API, sequências de chamadas, estrutura de módulos e classes e pontes nativas.
- Layout do repositório, caminhos de arquivos, nomes de funções e caminhos de testes.
- Esquemas de banco de dados, definições de tabelas e colunas e design de índices.
- Nomes de chaves de armazenamento persistidas, nomes de itens do armazenamento de chaves do SO e chaves de configuração.
- Formatos de transmissão: nomes de campos, layouts de bytes, strings de dados associados, caminhos de endpoints e códigos de status.
- Identificadores de bundle, identificadores de produtos de loja, configuração de assinatura e endpoints de ambiente.
- Valores exatos de ajuste para parâmetros de custo, timeouts, orçamentos de retentativa e limites de tamanho.
- Qualquer credencial, segredo ou valor por dispositivo.

**A linha entre os dois**

- **Constantes padrão são publicadas exatamente.** Um período padrão de código de uso único, um tamanho
  de chave de cifra, um comprimento de tag — estes são fixados por um padrão publicado e ocultá-los apenas obscureceria
  algo que já está no domínio público.
- **Valores de ajuste do produto são publicados como faixas ou como declarações qualitativas.** "Um número limitado
  de falhas dispara um cooldown" é publicado; o número não é. Um leitor pode julgar o
  comportamento sem obter um orçamento preciso para atacar.
- **Capacidade, não configuração.** "Apoia-se em um chip de segurança do dispositivo, liberado após um gesto"
  é publicado; a API, o nome do item e a sequência de chamadas não são.
- **O teste para qualquer frase**: ela descreve *o que é garantido* ou *como é construído*? Ela
  ajudaria um leitor a mirar em uma build específica? Ela nomeia um artefato, documento ou
  pessoa interna? Uma frase que falha em qualquer um destes é reescrita ou cortada.

**Sob solicitação**

Material de implementação mais profundo não é publicado. Quando um engajamento genuinamente precisa dele, ele é
compartilhado apenas sob um acordo escrito, e nunca em um repositório público — veja
[assurance §6](assurance.md#6-evidências-sob-nda).

**Relatórios de segurança**

Se você acredita ter encontrado uma vulnerabilidade, relate-a de forma privada pelo canal em
[SECURITY.md](SECURITY.md). Não abra uma issue pública. Inclua a plataforma e
versão afetadas, e nunca inclua conteúdos reais do cofre.

---

## Marcos

| # | Marco | Versão | Status | Tema |
|---|-----------|---------|--------|-------|
| M0 | [Fundação e shell do produto](milestones/m0-foundation.md) | 2.0 – 2.1 | Shipped | App multiplataforma, cofre local, desbloqueio único do armazenamento |
| M1 | [Cofre seguro para segredos](milestones/m1-secret-safe-vault.md) | 2.2.0 – 2.2.7 | Shipped | Códigos autenticadores, segredos apagáveis, higiene da área de transferência |
| M2 | [Raiz de confiança em hardware](milestones/m2-hardware-root-of-trust.md) | 2.2.7 | Shipped em quatro plataformas | Chave do cofre embrulhada em hardware, condicionada à presença |
| M3 | [Armazenamento de dados criptografado](milestones/m3-encrypted-data-store.md) | 2.2.8 | Shipped | Armazenamento relacional criptografado com migração verificada |
| M4 | [Transferência zero-trust](milestones/m4-zero-trust-transfer.md) | 2.3.0 | Shipped | Contêiner de backup selado, compartilhamento unidirecional, pareamento pós-quântico |
| M5 | [Carteira: cartões bancários](milestones/m5-wallet-bank-cards.md) | 2.5.0 | Planned | Divisão Conta / Carteira / Títulos, registros de cartões |
| M6 | [Carteira: criptomoedas](milestones/m6-crypto-wallet.md) | 2.5.0 | Planned | Registros de backup de cripto somente para armazenamento |
| M7 | [Passkeys](milestones/m7-passkeys.md) | 2.4.0 | Shipped | Armazenamento de passkeys e autenticador da plataforma |

Leia [open-questions.md](open-questions.md) para decisões de escopo em aberto e os limites de cada alegação.

## Legenda de status

| Status | Significado |
|--------|---------|
| Shipped | Disponível em uma build lançada |
| In progress | Parcialmente disponível; não completo em todas as plataformas suportadas |
| Planned | O design existe, a implementação não começou |

## Regras fundamentais

1. **Propriedades de segurança são invariantes, não funcionalidades.** As regras em
   [00-overview](milestones/00-overview.md#3-invariantes-transversais) se aplicam a todo marco.
   Enfraquecer uma exige um registro de decisão explícito.
2. **Segredos são bytes, não texto.** Um segredo descriptografado nunca é mantido como um tipo de string imutável;
   ele vive em um buffer apagável que tem exatamente um dono.
3. **Sem downgrade silencioso.** Gates de versão e protocolo recusam um par antigo em vez de recorrer
   a um caminho mais fraco.
4. **Metadados são dados.** Nomes de categorias, títulos de entradas e notas são tão confidenciais quanto os
   segredos ao lado deles.
5. **Os tipos de registro são isolados.** Os tipos de entrada do cofre (login, chave SSH, chave de API, par de chaves
   públicas/privadas) compartilham o armazenamento de entradas do cofre mas mantêm seus próprios conjuntos de campos; itens de
   autenticador, passkeys, cartões e backups de cripto não compartilham uma lista ou um esquema com eles.
6. **Alegações têm escopo.** Uma garantia aqui cobre dados em repouso e transporte de rede. Ela não
   alega sobreviver a um sistema operacional comprometido ou a um processo injetado em execução.

## Convenções

- "Chave do cofre" significa a chave simétrica de 32 bytes que protege o conteúdo do cofre.
- "Selado" significa criptografia autenticada sob uma chave que apenas a parte pretendida pode derivar.
- "Selado em hardware" significa que a chave do cofre é embrulhada por uma chave que não pode ser exportada de um
  chip de segurança ou keystore do SO, e liberá-la exige presença do usuário.
- "Tipo de entrada do cofre" significa login, chave SSH, chave de API ou par de chaves públicas/privadas. Cada tipo mostra
  apenas os campos de que precisa; apenas entradas de login são oferecidas pelo preenchimento automático de senhas e pela busca rápida.
- Números de versão referem-se às versões públicas do app.
- Identificadores de alegação (`CRY-nn`, `THR-nn`, `DAT-nn`, `ASR-nn`) são definidos uma vez e são citáveis.
  A CI verifica que nenhum fica pendente.
