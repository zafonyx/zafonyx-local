# M2 — Raiz de confiança em hardware

| | |
|---|---|
| **Versão** | 2.2.7 |
| **Status** | Shipped no Windows, macOS, iOS, visionOS e Android; Linux está planejado e web não é suportado |
| **Depende de** | M0, M1 |
| **Desbloqueia** | M4 (derivação da chave do banco de dados), M7 (presença na plataforma) |
| **Tema** | A chave do cofre é inutilizável para um processo do mesmo usuário sem a presença do usuário |

---

## 1. Objetivo

Antes do M2, a chave do cofre repousava no armazenamento seguro da plataforma. Isso protege contra outro usuário ou outra máquina, mas não contra um processo já em execução como o usuário conectado. O M2 muda onde a chave repousa e o que é necessário para liberá-la:

- A chave do cofre é encapsulada por uma chave que **não pode ser exportada** do hardware de segurança do dispositivo ou do keystore do SO.
- Liberá-la exige **presença do usuário** uma vez por inicialização do aplicativo.
- Uma pasta de dados do aplicativo copiada é inútil em uma plataforma com respaldo de hardware.

O texto cifrado do cofre não muda. A chave do cofre continua com 32 bytes e seu formato de criptografia por segredo permanece intacto.

---

## 2. Problema

O armazenamento seguro protege apenas o arquivo, não a chave:

| Situação | Antes do M2 |
|-----------|-----------|
| Outro usuário na mesma máquina | Protegido |
| A pasta de dados do aplicativo copiada para outra máquina | Protegido |
| Malware em execução como o usuário conectado | **A chave é legível sem qualquer prompt** |
| Um bloqueio de tela ou uma opção de biometria | **Sem efeito — o atacante nunca abre a interface** |

As duas últimas linhas são a razão de existir do M2. Um bloqueio voltado ao usuário não é uma fronteira de chave: qualquer coisa que consiga ler a entrada do armazenamento seguro como o usuário conectado pode descriptografar o cofre sem nunca exibir um prompt.

**Requisito:** um processo em execução como o usuário conectado não deve conseguir obter a chave do cofre do disco sem a presença do usuário.

---

## 3. Design

### 3.1 Princípio

A chave é encapsulada, não armazenada. A chave de desencapsulamento vive dentro de uma fronteira de segurança que o aplicativo não consegue ler, e a operação que desencapsula é condicionada a um gesto do usuário ou a uma credencial do dispositivo.

Três propriedades decorrem disso:

1. **Encapsulamento não exportável.** A chave de encapsulamento nunca existe em uma forma que possa ser copiada para fora do dispositivo.
2. **Liberação condicionada à presença.** O desencapsulamento exige aprovação por biometria, credencial do dispositivo ou PIN do dispositivo — não apenas uma leitura de arquivo.
3. **Texto cifrado estável.** Mudar como a chave é encapsulada nunca reescreve o conteúdo do cofre.

### 3.2 Níveis de capacidade

Em vez de uma implementação por plataforma, o produto visa um nível de capacidade e escolhe o melhor que o dispositivo suporta. Os níveis são ordenados; um dispositivo sempre usa o nível mais alto que consegue satisfazer.

| Nível | Custódia | Presença | Pasta de dados do aplicativo copiada |
|------|---------|----------|------------------------|
| A | Chip de segurança do dispositivo | Biometria do SO ou credencial do dispositivo | Não consegue desencapsular |
| B | Chip de segurança do dispositivo | Prompt de credencial do dispositivo | Não consegue desencapsular |
| C | Chip de segurança do dispositivo | PIN do aplicativo, verificado dentro do chip | Não consegue desencapsular; limite de tentativas imposto pelo chip |
| D | Keystore do SO, sem chip | Gesto do SO | Não consegue desencapsular silenciosamente; mais fraco se todo o perfil do usuário for copiado |
| E | Encapsulamento com custo de memória a partir do PIN do aplicativo | PIN do aplicativo | Pode ser atacado offline; usado apenas quando nada acima está disponível |

**Cobertura por plataforma**

| Plataforma | Custódia disponível |
|----------|-------------------|
| Windows | Chip de segurança do dispositivo quando presente, com ou sem um gesto do SO; keystore do SO caso contrário; encapsulamento com PIN do aplicativo como piso |
| macOS, iOS, visionOS | Chip de segurança do dispositivo, liberado após um prompt de credencial do dispositivo |
| Android | Armazenamento de chaves com respaldo de hardware quando presente; encapsulamento com PIN do aplicativo em emuladores e dispositivos sem ele |
| Linux (planejado) | Keystore do SO, com encapsulamento com PIN do aplicativo como piso. Um nível com respaldo de chip está planejado |

A detecção de capacidade ocorre em tempo de execução e nunca é obtida a partir de um sinalizador definido pelo usuário. Um dispositivo que relata um chip mas não consegue concluir a operação é tratado como não tendo um.

### 3.3 O que é armazenado

Apenas um **registro de encapsulamento** repousa no disco:

- a chave do cofre encapsulada,
- qual nível foi selecionado e uma referência não secreta que a plataforma usa para localizar a chave de encapsulamento,
- onde o nível permite, uma segunda cópia da chave do cofre encapsulada sob o PIN do aplicativo, para que um PIN esquecido possa ser redefinido.

O registro nunca contém a chave do cofre desencapsulada e nunca contém o PIN em forma legível. O registro de encapsulamento é a única cópia durável; não há cópia no servidor nem custódia de terceiros.

### 3.4 Presença e comportamento da sessão

- **Uma vez por inicialização do aplicativo.** O gesto é solicitado quando o aplicativo é iniciado, não a cada desbloqueio da interface.
- **O bloqueio da interface mantém a sessão.** Bloquear a janela ou retomar da bandeja do sistema não descarta a chave e não solicita novamente.
- **Novo processo, novo prompt.** Um processo novo sempre exige presença.
- **Sem rebaixamento silencioso.** Cancelar o prompt deixa o cofre bloqueado. O aplicativo não recorre a um nível mais fraco na mesma tentativa.

Uma vez liberada, a chave não repousa no runtime do aplicativo como um buffer de texto simples de longa duração. No Windows, macOS, iOS, visionOS e Android, ela é mantida dentro de uma sessão nativa protegida e usada por operação; um despejo de memória (crash dump) não contém uma chave do cofre legível. No Linux, quando for lançado, ela é mantida na memória do processo até que exista um backend nativo.

### 3.5 Regras de PIN

| Regra | Comportamento |
|------|-----------|
| Formato | Um PIN de dígitos com tamanho limitado, com um comprimento mínimo imposto |
| Quando é solicitado | Uma vez por inicialização do aplicativo; não no bloqueio da interface nem na retomada da bandeja |
| Entradas erradas | Após um número limitado de falhas consecutivas, novas tentativas são recusadas por um curto período de espera; um sucesso zera o contador |
| Limite imposto pelo chip | Onde o nível usa um chip, falhas repetidas também atingem o limite de tentativas do hardware; o aplicativo não o zera |
| Alteração do PIN | Reencapsula a mesma chave do cofre; o conteúdo do cofre permanece intacto |
| PIN esquecido | Redefinível onde o dispositivo suporta um gesto do SO mais uma cópia do PIN selada pelo chip. Onde não suporta, o aplicativo declara que a recuperação não está disponível em vez de fingir o contrário |
| PIN armazenado | Nunca recuperável em forma legível. Onde um chip consegue selá-lo, existe uma cópia selada; onde não consegue, não existe cópia legível em lugar algum |

O comprimento exato do PIN, a contagem de falhas e o período de espera são valores de ajuste e são omitidos. O que
o usuário observa é o comportamento descrito acima, e toda afirmação sobre ele se limita a isso.

### 3.6 Caminho de atualização

Um cofre criado antes do M2 é migrado na primeira inicialização após a atualização:

- a chave existente é encapsulada sob o melhor nível disponível **antes** de qualquer coisa ser excluída;
- o novo encapsulamento é verificado desencapsulando-o e comparando com a chave existente;
- só então a entrada de armazenamento antiga é removida;
- se o encapsulamento ou a verificação falhar, a entrada antiga é mantida e o cofre permanece bloqueado.

Um cofre nunca tem sua chave trocada para se recuperar de uma falha de encapsulamento. Um registro de encapsulamento corrompido ou ilegível deixa o aplicativo bloqueado com uma explicação explícita; ele nunca gera uma nova chave do cofre sobre dados existentes.

---

## 4. Decisões e alternativas rejeitadas

| Rejeitado | Por quê |
|----------|-----|
| Selar a chave ao chip sem autorização | Qualquer processo naquela inicialização poderia desencapsulá-la, o que falha com o requisito |
| Um armazenamento de credenciais do SO legível por qualquer processo do mesmo usuário | É exatamente a ameaça que o M2 visa |
| Um sinalizador de biometria "aprovada" como barreira | Um booleano não vincula a chave; ele pode ser reportado sem que a chave seja liberada |
| Uma primitiva de plataforma que só consegue assinar, não descriptografar | Ela não consegue desencapsular uma chave encapsulada |
| Uma chave do cofre em texto simples de longa duração no runtime do aplicativo | Exposta a despejos de memória e inspeção de memória |
| Criptografar a chave em memória com outro segredo do aplicativo | O texto cifrado e o meio de desencapsulá-lo viajam juntos; nenhuma proteção contra um despejo |
| Recorrer ao PIN após um gesto cancelado | Permitiria que um atacante local dispensasse o prompt e adivinhasse o PIN |
| Armazenar o PIN em uma entrada do cofre | Mistura uma credencial do dispositivo com dados do cofre |

---

## 5. Componentes

Publicados no nível de responsabilidade, não de estrutura de código:

| Responsabilidade | Papel |
|----------------|------|
| Detecção de capacidade | Determinar qual nível o dispositivo consegue satisfazer, em tempo de execução |
| Encapsulamento de chave | Encapsular e desencapsular a chave do cofre dentro da fronteira de segurança da plataforma |
| Sessão protegida | Manter a chave liberada durante a vida do processo sem uma cópia legível em repouso |
| Custódia do PIN | Definir, alterar, verificar e — onde suportado — redefinir o PIN sem armazená-lo de forma legível |
| Ciclo de vida | Inicialização a frio, migração, estados de falha e de bloqueio |
| Serviço de bloqueio | Estado de bloqueio, limites de tentativas e mensagens de recuperação voltadas ao usuário |

A estrutura interna de cada implementação de plataforma não é publicada.

---

## 6. Security properties

Estas são as garantias que o M2 deve fornecer, declaradas de modo que possam ser verificadas de fora da implementação:

- [x] Um disco roubado, ou a pasta de dados do aplicativo copiada para outra máquina, não fornece a chave do cofre em uma plataforma com respaldo de hardware.
- [x] Um processo em execução como o usuário conectado não consegue obter a chave do cofre sem que o usuário aprove a solicitação.
- [x] Cancelar o prompt de presença deixa o cofre bloqueado, sem fallback mais fraco naquela tentativa.
- [x] Após uma inicialização bem-sucedida, bloquear a interface ou retomar da bandeja não solicita novamente nem descarta a chave.
- [x] A chave não repousa no runtime do aplicativo como texto simples legível em nenhuma plataforma com respaldo de hardware.
- [x] Um chip de segurança com falha ou ausente degrada para um nível inferior documentado em vez de quebrar o aplicativo ou enfraquecer o cofre silenciosamente.
- [x] Um registro de encapsulamento corrompido mantém o cofre bloqueado e nunca cria uma chave substituta.
- [x] Alterar o PIN preserva o cofre e não pode deixá-lo preso no meio da alteração.
- [x] Cada versão é verificada em dispositivos reais para cada nível, incluindo uma máquina sem chip de segurança.

---

## 7. Riscos e itens em aberto

| Risco / lacuna | Status |
|------------|--------|
| Um processo vivo que já esteja comprometido poderia interferir durante uma operação | **Aceito e fora do escopo.** O encapsulamento em hardware fortalece cópias offline e a memória em repouso; não derrota injeção de código |
| O nível somente com PIN pode ser atacado offline | Aceito onde não existe hardware de segurança; a tela de configuração diz isso e recomenda um gesto do SO |
| Nenhum nível com respaldo de chip no Linux (planejado) | Lacuna conhecida para a plataforma planejada; a afirmação "selado em hardware" está documentada como aplicável apenas a Windows, macOS, iOS, visionOS e Android |
| Presença removida após o registro (gesto ou chip indisponível) | O aplicativo recorre ao que o dispositivo suporta agora e informa isso |
| PIN esquecido sem gesto do SO e sem cópia selada | Não recuperável; o aplicativo declara isso em vez de oferecer um caminho de recuperação inalcançável |
| Um sistema operacional comprometido | Fora do escopo; nenhum controle em nível de aplicativo sobrevive a isso |

---

## 8. Provenance

Derivado do comportamento entregue na versão 2.2.7 e do histórico público de versões. Escolhas de API por plataforma, estrutura interna de módulos, nomes de itens do armazenamento de chaves e sequências de chamadas nativas são omitidos sob o modelo de divulgação no [índice](../documentation-set.md).
