# M6 — Carteira: criptomoedas

| | |
|---|---|
| **Release** | 2.5.0 |
| **Status** | Planned — formato do registro fixado no design da Carteira para não ser reaberto |
| **Depende de** | M5 (página Carteira, padrão de armazenamento por registro) |
| **Desbloqueia** | — |
| **Tema** | Armazenar backups de criptomoedas sem se tornar uma carteira de criptomoedas |

---

## 1. Objetivo

Permitir que o usuário guarde o material de recuperação de uma carteira de criptomoedas no mesmo cofre local, como um tipo de registro próprio:

- Registros cientes da rede (Bitcoin, Ethereum, BNB chain, Tron, Solana, XRP, Litecoin, Dogecoin, outra).
- Campos públicos (email, endereço, memo, caminho de derivação) legíveis sem etapa de revelação.
- Campos secretos (palavras de recuperação, passphrase extra, chave privada, chave pública estendida) criptografados com a chave do cofre.
- Nenhuma interação com a blockchain: sem saldo, envio, recebimento, chamadas de rede, geração de chaves ou derivação de endereços.

O propósito é armazenamento seguro e recuperação legível, não substituir um aplicativo de carteira.

---

## 2. Problema

O material de recuperação de criptomoedas não se encaixa nem em uma conta nem em um cartão bancário:

- Uma frase de recuperação ou chave privada não é uma senha, e o registro não tem nome de usuário nem URL.
- Carteiras abrangem várias redes com formatos de backup diferentes.
- Informações públicas precisam ser legíveis, enquanto o material de recuperação nunca deve ser exibido por padrão.
- Colocar esses campos no armazenamento de contas tornaria todo caminho de conta ciente da rede e arriscaria expor uma frase semente por meio da busca de contas ou do backup.

O M5 rejeitou uma lista de carteira compartilhada com um campo de tipo pelo mesmo motivo que os cartões foram rejeitados: dois esquemas em uma lista falham juntos e forçam cada release a tolerar linhas que não consegue editar.

---

## 3. Design

### 3.1 Tipo de registro

| Item | Valor |
|------|-------|
| Armazenamento | Lista plana de registros própria, no mesmo estilo dos itens do autenticador e dos cartões |
| Chave de backup | Lista opcional própria no payload de backup |
| Mesclagem | Recriptografar por identificador, depois dos cartões |
| Compatibilidade | Uma build anterior à 2.5.0 ignora a lista de criptomoedas; uma build 2.5.0 a mescla; uma lista vazia é omitida |

### 3.2 Campos

Um registro de criptomoedas contém seu próprio identificador, a rede, um nome de ativo opcional, um rótulo de exibição, um
email opcional, o endereço público, um memo ou destination tag opcional, um caminho de derivação
opcional e um horário da última atualização — além de até quatro campos secretos.

As **palavras de recuperação, a passphrase extra, a chave privada e a chave pública estendida são texto cifrado**. Todos
os outros campos são metadados confidenciais. Pelo menos um entre palavras de recuperação, chave privada ou chave
pública estendida é obrigatório.

Email, endereço, memo e caminho de derivação são exibidos sem etapa de revelação. Palavras de recuperação, passphrase
extra, chave privada e chave pública estendida ficam mascarados até serem revelados.

### 3.3 Redes

| Rede | Material de backup típico |
|---------|-------------------------|
| Bitcoin | endereço, lista de palavras, passphrase opcional, chave privada, chave pública estendida, caminho de derivação |
| Ethereum | endereço, lista de palavras, passphrase opcional, chave privada ou exportação de keystore; nome de ativo opcional |
| BNB chain | endereço, lista de palavras, chave privada, memo opcional; nome de ativo opcional |
| Tron | endereço, lista de palavras ou chave privada; nome de ativo opcional |
| Solana | endereço base58, lista de palavras ou chave privada |
| XRP | endereço mais destination tag |
| Litecoin | backup no formato Bitcoin |
| Dogecoin | endereço, lista de palavras ou chave privada |
| Outra | nome fornecido pelo usuário, com os campos que o usuário fornecer |

Campos comuns a todas as redes: rede, rótulo, email, endereço, palavras de recuperação, chave privada.

Se um registro restaurado tiver um campo que o editor normalmente oculta, exiba o campo mesmo assim para que o valor não fique preso.

O formato do endereço é um **aviso não bloqueante**; salvar nunca é recusado. Cada rede suportada tem uma dica leve de formato (prefixo ou família de comprimento), e "outra" não tem verificação.

A entrada BNB significa uma carteira da BNB chain, não um login de exchange, chave de API ou segredo de API. Credenciais de exchange permanecem como contas.

### 3.4 Criptografia

- Reutilize a chave do cofre e o mesmo serviço de criptografia autenticada usado para senhas, segredos do autenticador e cartões, para os quatro campos secretos.
- Descriptografe apenas para revelar, editar, copiar ou recriptografar na restauração.
- Limpe os bytes descriptografados após o uso.
- Nunca registre em log palavras de recuperação, a passphrase extra, uma chave privada ou uma chave pública estendida.
- Na restauração, recriptografe cada segredo presente com a chave local. Um segredo com falha faz falhar essa lista; nunca grave uma lista de criptomoedas parcial.
- No carregamento, não substitua um segredo com falha por um valor vazio; exiba-o como ilegível.
- Segredos opcionais vazios são omitidos, não armazenados como texto cifrado vazio.

### 3.5 UI da Carteira

A página Carteira ganha um controle **Cartões bancários | Cripto**. Alternar não altera o outro armazenamento.

- Adicionar um registro de criptomoedas começa com um seletor de rede; o editor então mostra os campos daquela rede.
- Linha da lista: nome da rede, rótulo, email, endereço truncado e memo quando definido.
- A busca filtra apenas rede, nome do ativo, rótulo, email, endereço e memo; ela não descriptografa um segredo.
- Copie endereço e memo a partir da linha; copie os campos secretos apenas do editor revelado, por meio do serviço de área de transferência.
- Rótulo sugerido quando vazio: nome da rede mais endereço truncado.
- Excluir um registro de criptomoedas remove apenas ele; não afeta cartões, contas ou registros do autenticador.

### 3.6 Comportamento de mesclagem

- Mesmo identificador: o horário de atualização mais recente vence.
- Identificador desconhecido: anexar.
- Nunca corresponder por rótulo ou endereço.
- Preserve campos desconhecidos em um registro para que um campo mais novo não seja removido por um salvamento mais antigo.
- Ordem de restauração: contas, itens do autenticador, cartões, registros de criptomoedas.

---

## 4. Decisões e alternativas rejeitadas

| Decisão | Por quê |
|----------|-----|
| Armazenamento de criptomoedas separado | Um esquema, um domínio de falha, mesclagem e chave de backup independentes |
| Separado do armazenamento de cartões | Sensibilidade diferente e fluxo de edição diferente |
| A rede é um valor armazenado, não um rótulo de texto livre | Bitcoin, Ethereum e BNB devem ser tipos reais que a UI renderiza corretamente |
| Campos públicos em texto claro, segredos criptografados | Endereço e memo precisam ser legíveis; o material de recuperação não deve ser |
| Apenas armazenamento | Recursos de blockchain adicionariam chamadas de rede, derivação de endereços e uma superfície de ataque muito maior |
| Caminho de derivação e chave pública estendida armazenados como texto | O usuário cola um backup; o aplicativo não calcula nem valida uma carteira |
| Incompatibilidade de endereço é um aviso | Um endereço válido, mas incomum, não deve ser bloqueado |

Rejeitados: tipos de conta, uma lista de carteira compartilhada, geração de semente, exibição de saldo, envio e recebimento, QR codes de pagamento, consultas a serviços de nomes, RPC de rede, validação de wordlist e cálculo de um endereço a partir do material armazenado.

---

## 5. Componentes

| Responsabilidade | Papel |
|---------------|------|
| Registros de criptomoedas | Campos, metadados de rede, avisos de validação |
| Armazenamento de criptomoedas | Carregar, salvar, exportar, recriptografia na restauração, mesclagem por identificador |
| Integração de backup | Lista opcional de criptomoedas após os cartões |
| UI da Carteira | Alternância Cartões bancários / Cripto, seletor de rede, editor, revelação e cópia |
| Localização | Nomes de redes e rótulos de campos em todos os idiomas suportados |

---

## 6. Security properties

- [ ] Registros de criptomoedas ficam em seu próprio conjunto de registros, não na lista de cartões nem no armazenamento de contas.
- [ ] Registros de Bitcoin, Ethereum e BNB são salvos com a rede definida e exibem essa rede.
- [ ] Palavras de recuperação, passphrase extra, chave privada e chave pública estendida são texto cifrado em repouso.
- [ ] Email, endereço, memo e caminho de derivação são exibidos como texto claro.
- [ ] Pelo menos um entre palavras de recuperação, chave privada ou chave pública estendida é obrigatório.
- [ ] O aplicativo não gera chaves, não deriva endereços nem exibe saldo.
- [ ] Backup e transferência carregam a lista de criptomoedas e recriptografam esses segredos.
- [ ] Uma build anterior à Carteira ignora a lista de criptomoedas sem corromper seus próprios registros.
- [ ] Excluir um registro de criptomoedas não afeta cartões, contas ou registros do autenticador.
- [ ] A busca nunca descriptografa um campo secreto.

---

## 7. Riscos e itens em aberto

| Risco | Mitigação |
|------|------------|
| Uma frase de recuperação ou chave privada é o segredo de maior valor no aplicativo | Criptografar em repouso, mascarar por padrão, revelar sob demanda, nunca registrar em log, limpar buffers |
| Segredos restaurados podem ser texto cifrado sob a chave de outro dispositivo | Recritografar na restauração; falhar a lista inteira em vez de gravar uma parcial |
| Usuários podem esperar funcionalidade de carteira | O texto da UI declara apenas armazenamento; sem controles de saldo, envio ou recebimento |
| Um caminho de derivação pode ser confundido com um caminho validado | Rotulá-lo como texto fornecido pelo usuário; nunca derivar um endereço |
| Ainda não há identificador de conta estável | Registros de criptomoedas usam seu próprio identificador e não dependem da identidade da conta |

---

## 8. Provenance

Resume o escopo da 2.5.0 conforme planejado, junto com cartões bancários no mesmo lançamento da Carteira. Chaves de armazenamento e localizações de código-fonte são omitidas sob o modelo de divulgação no [índice](../documentation-set.md).
