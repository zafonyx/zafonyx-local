# Monitor de dados local

Um manual prático para observar o que o Zafonyx Local envia pela rede, de fora do aplicativo,
com uma ferramenta de captura de pacotes que você mesmo executa. É uma receita de verificação, não uma descrição dos
internos do produto.

| | |
|---|---|
| **Document status** | Public |
| **Aplica-se a** | 2.0 até 2.4.1 (Shipped); itens planejados marcados |
| **Plataforma** | macOS e Windows |
| **Leia junto com** | [proteção de dados](data-protection.md) para os caminhos de saída declarados, [garantia](assurance.md) para o que é e não é verificado |

---

## 1. O que este manual mostra, e o que não mostra

A afirmação do produto é estreita e testável: não há servidor que armazene dados do cofre, nenhuma análise de produto
e nenhuma sincronização em nuvem. A sincronização em rede local e o compartilhamento unidirecional são somente dispositivo a dispositivo.
O relatório de falhas é opcional e pode ser desativado nas Configurações.

Este manual permite observar o tráfego de rede atribuído ao processo do aplicativo e comparar o que você
vê com essa afirmação, no macOS ou no Windows.

O que ele **mostra**:

- Quais endereços remotos o processo do aplicativo contata enquanto você executa uma ação.
- O nome do servidor (SNI) de uma conexão HTTPS, quando presente.
- Contadores de bytes por conexão, para que você distinga um handshake de uma transferência.

O que ele **não mostra**:

- O conteúdo dos payloads. O TLS não é interceptado, então isto é apenas metadados.
- Qual entrada do cofre, se alguma, está envolvida em uma conexão.
- Se uma conexão que você não acionou teria acontecido em outro momento.

---

## 2. Pré-requisitos

| Requisito | macOS | Windows |
|-------------|-------|---------|
| Sistema operacional | Qualquer macOS atual | Qualquer Windows atual |
| `rustnet` | Um monitor de rede de terminal de código aberto de terceiros. Instale-o a partir do próprio projeto: [guia de instalação](https://github.com/domcyrus/rustnet/blob/main/INSTALL.md), [中文安装指南](https://github.com/domcyrus/rustnet/blob/main/INSTALL.zh-CN.md) | Mesma ferramenta e opções de instalador; requer Npcap para captura (veja abaixo) |
| Driver de captura de pacotes | nenhum — a interface de captura integrada é usada | **Npcap**, instalado separadamente a partir do próprio projeto. As configurações padrão do Npcap são suportadas pelas versões atuais |
| `jq` | Homebrew | Scoop, Chocolatey ou winget |
| Terminal elevado | `sudo` | Um terminal elevado pode ser necessário, dependendo das opções escolhidas quando o Npcap foi instalado |
| Zafonyx Local | Em execução, pelo menos desbloqueado, para que o processo exista | O mesmo |

`rustnet` não faz parte do Zafonyx Local, não é distribuído com ele e não é endossado por ele. Sua
saída é apenas tão precisa quanto sua própria atribuição de processos.

---

## 3. Encontre a interface que transporta seu tráfego

O nome do dispositivo nem sempre é o que você espera, então verifique em vez de presumir.

### 3.1 macOS

```bash
networksetup -listallhardwareports
```

Procure o bloco `Hardware Port: Wi-Fi` e leia o valor `Device:` ao lado — por exemplo
`en1` em vez de `en0`.

Verifique em relação à rota padrão:

```bash
route -n get default
```

```text
 route to: default
destination: default
       mask: default
    gateway: 192.168.1.1
  interface: en1
      flags: <UP,GATEWAY,DONE,STATIC,PRCLONING,GLOBAL>
 recvpipe  sendpipe  ssthresh  rtt,msec    rttvar  hopcount      mtu     expire
       0         0         0         0         0         0      1500         0
```

O valor `interface:` nessa saída é o que deve ser passado à ferramenta de captura.

### 3.2 Windows

Liste os adaptadores e seus status:

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
```

A coluna `Name` é o nome amigável do adaptador, por exemplo `Wi-Fi`. A ferramenta de captura aceita
tanto esse nome amigável quanto o nome de dispositivo sob o qual o driver de captura registra o adaptador, e
resolve o nome amigável para você.

Para ver as interfaces que a própria ferramenta considera capturáveis, e como ela as chama:

```powershell
rustnet --list-interfaces
```

Passe o nome escolhido para `-i`, entre aspas se contiver um espaço.

---

## 4. Capture apenas as conexões do aplicativo

A expressão `--filter` mantém apenas conexões atribuídas ao processo do aplicativo; as demais
opções tornam a saída legível por máquina e previsível.

As flags são as mesmas nas duas plataformas. Apenas a sintaxe de continuação do shell e o prompt
elevado diferem.

### 4.1 macOS

Substitua `en1` pela sua interface:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns
```

### 4.2 Windows

Substitua `Wi-Fi` pelo nome do seu adaptador, e inicie o terminal como elevado se o Npcap foi instalado
para restringir a captura a administradores:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns
```

O caractere de continuação de linha do PowerShell é um acento grave no final da linha, não uma barra invertida:

```powershell
rustnet -i "Wi-Fi" `
  --headless `
  --filter "process:zafonyx" `
  --output jsonl-delta `
  --refresh-interval 5000 `
  --no-resolve-dns
```

### 4.3 O que as flags fazem

- `--headless` — sem interface interativa, adequado para redirecionamento por pipe.
- `--filter 'process:zafonyx'` — restringe ao processo do aplicativo. A correspondência é uma substring
  insensível a maiúsculas contra o nome do processo, então corresponde tanto ao nome do executável no Windows quanto ao
  nome do processo no macOS.
- `--output jsonl-delta` — um objeto JSON por evento, emitindo mudanças em vez de instantâneos completos.
- `--refresh-interval 5000` — uma cadência de relatório de cinco segundos.
- `--no-resolve-dns` — os endereços permanecem numéricos, então nenhum tráfego DNS extra é gerado pelo
  próprio monitor.

---

## 5. Reduza o fluxo a registros que importam

O programa `jq` abaixo é idêntico nas duas plataformas; apenas o comando de captura anterior a ele
muda. No macOS:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

No Windows, a mesma coisa em uma linha no PowerShell:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

Um registro é impresso somente quando todas as três condições são verdadeiras:

1. `type` é `delta` ou `snapshot`.
2. `connection_count` é maior que zero.
3. O array `connections` não está vazio — uma segunda proteção, para que uma contagem e um array que discordem
   nunca produzam uma linha vazia.

Campos em cada registro emitido:

| Campo | Significado |
|-------|---------|
| `type` | `snapshot` ou `delta` |
| `ts` | Carimbo de data/hora do evento |
| `connection_count` | Conexões contadas neste evento |
| `pid`, `process` | Processo ao qual a conexão é atribuída |
| `remote` | Endereço remoto e porta |
| `sni` | Nome do servidor para HTTPS, quando presente |
| `proto` | Protocolo de transporte |
| `bytes_sent`, `bytes_recv` | Contadores de bytes para esta conexão |

---

## 6. Guarde um registro da sessão

Anexe os registros reduzidos a um arquivo temporário para que a sessão possa ser revisada depois.

macOS:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' \
>> /tmp/zafonyx_only.jsonl
```

Windows:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' | Add-Content -Encoding utf8 "$env:TEMP\zafonyx_only.jsonl"
```

O arquivo temporário não é criptografado e não contém conteúdos do cofre, mas registra os endereços
que seu dispositivo contatou. Exclua-o quando a revisão terminar.

---

## 7. Restringindo a conexões HTTPS com um nome de servidor

Se você só se importa com conexões que nomeiam um servidor, adicione um termo ao `select`:

```bash
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0 and (.connections[]?.sni != null))'
```

Espere que isso oculte conexões que não carregam nome de servidor, incluindo DNS simples e algumas conexões fixadas ou
literais de IP. Um resultado vazio sob este filtro não é evidência de que nenhum tráfego
ocorreu — verifique o arquivo sem filtro antes de tirar essa conclusão.

---

## 8. Os nomes de servidor esperados (allow-list)

Um registro cujo `sni` é um dos nomes abaixo é tráfego esperado. Um registro com qualquer outro
nome de servidor, atribuído ao processo do aplicativo, não é esperado e vale a pena ser relatado pelo
canal em [SECURITY.md](SECURITY.md).

A lista depende da versão que instalou. A versão de loja (conta) contacta apenas o servidor sentry.io, e apenas
enquanto os relatórios de falhas estão ativos em Definições. A versão de máquina única contacta os quatro abaixo.

### 8.1 Versão de loja (conta)

| Nome do servidor (`sni`) | Finalidade | O que recebe |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | Relatórios de falhas, ativados por padrão, enviados apenas enquanto os mantiver ativos | Detalhes técnicos da falha; nunca o seu cofre |

Esse é o único nome de servidor que a versão de loja (conta) contata.

### 8.2 Versão de máquina única

| Nome do servidor (`sni`) | Finalidade | O que recebe |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | Relatórios de falhas, ativados por padrão, enviados apenas enquanto os mantiver ativos | Detalhes técnicos da falha; nunca o seu cofre |
| `app.passwordsafevault.com` | Verificação de atualizações, para saber se existe uma versão mais recente | Sem dados do cofre |
| `api.circlecoin.me` | Encomendas e pagamentos, com os detalhes da sua compra | Sem dados do cofre |
| `app.circlecoin.me` | Verificação de licença, para confirmar que este dispositivo já pagou | Sem dados do cofre |

A versão de loja contacta apenas o servidor sentry.io; a de máquina única contacta os quatro. Nenhum deles
recebe o seu cofre, os títulos das entradas ou a chave do cofre. Se aparecer algo diferente em nome da aplicação,
diga-nos através do canal em [SECURITY.md](SECURITY.md).

O servidor de relatórios de falhas é publicado apenas pelo nome. Nada sobre a configuração da aplicação para
esse serviço é publicado — o modelo de divulgação em [documentation-set.md](documentation-set.md) retém
detalhes de configuração e valores por dispositivo. Uma captura mostra-lhe o servidor de qualquer forma.

### 8.3 Transferência em rede local (não é um servidor público)

A sincronização em rede local e o compartilhamento unidirecional são ponto a ponto entre dois dispositivos na mesma rede local
(Ethernet ou Wi-Fi). Eles não contatam nenhum servidor público, então nenhum nome de servidor aparece em uma
captura para esse tráfego — o par é um endereço na sub-rede local, não um `sni` público.

O dispositivo receptor escuta apenas enquanto uma janela de pareamento de sincronização ou compartilhamento está aberta, e apenas na
interface de rede local. Não é um servidor aberto: não é alcançável a partir da internet e
para de escutar quando a janela termina.

A transferência usa um handshake de sessão pós-quântico e criptografia autenticada de cada corpo de mensagem
(veja [criptografia](cryptography.md)). Nenhum conteúdo do cofre, metadado de entrada ou chave do cofre
viaja em texto claro, e nada é enviado à internet. Uma versão de protocolo legada aposentada é
recusada em vez de aceita.

### 8.4 Resuma o que o aplicativo realmente contatou

Colete os nomes de servidor distintos vistos em uma sessão:

```bash
jq -r '.connections[]?.sni' /tmp/zafonyx_only.jsonl | sort -u
```

No Windows, contra o arquivo temporário gravado pelo comando PowerShell em §6:

```powershell
jq -r '.connections[]?.sni' "$env:TEMP\zafonyx_only.jsonl" | Sort-Object -Unique
```

Compare o resultado com as tabelas acima. Entradas com uma linha vazia são conexões que não carregam
nome de servidor — DNS simples, ou uma conexão feita a um endereço em vez de um nome — e não são
evidência sobre o aplicativo de nenhuma forma.

---

## 9. Uma sessão que você pode comparar com a afirmação

1. Inicie a captura em um terminal, gravando no arquivo temporário.
2. Bloqueie o aplicativo e deixe-o bloqueado por um minuto. Nada deve ser enviado enquanto ele repousa.
3. Desbloqueie, revele uma entrada e deixe um código de uso único mudar. Cada uma dessas ações não deve contatar
   nada; não há servidor a contatar.
4. Acione uma ação que use a rede deliberadamente — uma verificação de atualização, uma verificação de direito ou um
   relatório de falha ativado — e confirme que o nome do servidor é um dos nomes esperados em §8,
   e que esse é o único tipo de evento que produz um registro.
5. Pare a captura e leia o arquivo temporário.

---

## 10. Lendo o resultado com honestidade

- **Nada capturado não é prova de nada enviado.** Uma sessão curta amostra uma janela; um
  agendamento que você não acionou fica fora dela.
- **Uma conexão a uma loja de plataforma é esperada onde a plataforma exige uma.** O direito
  é verificado contra a loja que o emitiu, como descrito em
  [proteção de dados](data-protection.md). A versão de máquina única verifica adicionalmente
  direito e atualizações contra seus próprios endpoints, listados em §8.2.
- **O relatório de falhas é controlado pelo usuário.** Se você o ativou, uma falha pode produzir uma conexão
  que uma sessão limpa não produziria.
- **O monitor não é o aplicativo.** A atribuição depende de a ferramenta de captura ler corretamente a tabela de
  processos; um endereço marcado para o processo do aplicativo é uma declaração dessa ferramenta.
- **A atribuição de processos difere por plataforma.** No macOS, a ferramenta usa a interface de captura que
  carrega metadados de processo. No Windows, ela prefere o Event Tracing for Windows e recorre às
  tabelas de conexões do sistema quando o rastreamento não está disponível — nesse fallback, um processo muito curto
  pode passar despercebido entre instantâneos da tabela, e linhas sem dono de socket podem aparecer sem
  nome de processo. Um registro sem nome de processo não é evidência sobre o aplicativo de nenhuma forma.
- **Isto não substitui o modelo de ameaças.** Veja [modelo de ameaças](threat-model.md) para contra o que o produto
  se defende e não se defende.
