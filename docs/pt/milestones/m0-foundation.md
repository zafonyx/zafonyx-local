# M0 — Fundação e shell do produto

| | |
|---|---|
| **Releases** | 2.0 – 2.1 |
| **Status** | Shipped |
| **Depende de** | — |
| **Desbloqueia** | M1, M2, M3 |
| **Tema** | Um cofre local-first e multiplataforma com desbloqueio único da loja |

---

## 1. Objetivo

Entregar um cofre local utilizável no Windows, macOS, iOS e Android, no qual o cofre é local, os segredos são criptografados em repouso e o desbloqueio pago é uma compra única na loja, em vez de uma assinatura ou de uma conta.

O M0 é a base que os marcos de segurança posteriores endurecem. Vários de seus atalhos são a razão pela qual M1–M4 existem.

---

## 2. Problema

O produto precisava de um shell funcional antes de poder justificar uma arquitetura de segurança:

- Quatro plataformas com regras diferentes de entrada, empacotamento e loja.
- Um cofre sem sistema de contas: instale e use diretamente, sem login nem perfil remoto.
- Um desbloqueio pago que funciona offline e sobrevive à reinstalação sem um servidor de licenças.
- Um modelo de dados simples o suficiente para entregar: categorias de entradas de login.

---

## 3. Design

### 3.1 Shell da aplicação

- Uma única base de código Flutter com um shell de navegação compartilhado.
- No desktop, o app fecha para a bandeja do sistema em vez de encerrar, com um menu de bandeja (mostrar, busca rápida, iniciar com o sistema, sair) e um atalho global de busca rápida que abre uma janela de busca compacta.
- Inicialização opcional no login do SO.
- No mobile, usa-se navegação inferior; no desktop, uma barra lateral com os mesmos destinos.
- Interface localizada; o produto é distribuído em 13 idiomas.

### 3.2 Modelo de dados do cofre

Um mapa de nome de categoria para uma lista ordenada de entradas, persistido como um único documento.

Uma entrada contém um título, sua senha, uma nota opcional e um horário da última atualização. Apenas a senha
é texto cifrado; o título e a nota são armazenados como metadados confidenciais. Um título é único
dentro de sua categoria, e seu comprimento é limitado.

- A ordem das categorias é a ordem das chaves do mapa; as entradas são ordenadas da mais recente para a mais antiga pelo horário de atualização.
- A primeira instalação cria duas categorias de exemplo.

### 3.3 Criptografia e armazenamento de chaves

- Uma chave de cofre de 32 bytes é gerada no primeiro uso.
- Cada senha usa criptografia autenticada com um nonce aleatório.
- A chave do cofre era protegida pelo armazenamento seguro da plataforma; o encapsulamento por hardware e a presença por uso
  chegam no M2.

### 3.4 Conjunto de recursos

| Área | Comportamento |
|------|-----------|
| Cofre | Categorias, entradas de login, adicionar / editar / excluir, mover entre categorias, títulos únicos |
| Gerador | Comprimento e conjuntos de caracteres ajustáveis, indicador de força, copiar |
| Segurança | Pontuação mais lista de senhas fracas / reutilizadas / antigas, detalhamento da entrada |
| Busca | Correspondência de múltiplos termos com frases entre aspas |
| Backup | Exportação JSON e mesclagem por horário de atualização |
| Bloqueio | Tela de bloqueio com PIN, biometria opcional, bloqueio automático, bloqueio manual |
| Sistema de contas | Nenhum: o cofre abre diretamente, sem login nem perfil remoto |
| Configurações | Idioma, tema, configurações da área de transferência, gerenciamento de dados |
| Perfil | Informações locais de uso e restauração de compra; sem login de conta |

### 3.5 Desbloqueio pago

- Compra única não consumível: pelas lojas das plataformas, ou diretamente para a build de máquina única.
- A restauração é suportada, incluindo o uso offline de um direito já verificado.

### 3.6 Empacotamento

- Builds de desktop e mobile são produzidos a partir de um pipeline compartilhado.
- Cada plataforma é distribuída por sua loja nativa e, quando aplicável, por um download do fornecedor.
- Metadados da loja e páginas de política são preparados por plataforma.

---

## 4. Decisões que sobreviveram ao M0

1. **Cofre somente local.** Nenhum servidor armazena o cofre ou a chave.
2. **Modelo categoria → entrada.** Ainda é o armazenamento de entradas de login (contas); os tipos de entrada do cofre adicionados na 2.3.8 compartilham o armazenamento com seus próprios campos, e outros tipos de registro ganham seus próprios armazenamentos.
3. **Criptografia autenticada por segredo.** Ainda é a primitiva em todos os marcos posteriores.
4. **Desbloqueio único da loja.** Inalterado; apenas a máquina de estados do direito foi endurecida.
5. **Sem sistema de contas.** O cofre abre diretamente, sem login, login social ou perfil remoto.
6. **Título único por categoria.** Ainda é imposto pelo banco de dados criptografado no M3.
7. **13 idiomas.** Todo recurso posterior adiciona strings a todos eles.

---

## 5. Limitações que forçaram marcos posteriores

| Limitação | Resolvida por |
|------------|-----------|
| A chave do cofre era protegida apenas pelo armazenamento seguro do SO | M2 — encapsulamento por hardware / SO com um gesto do usuário |
| Senhas descriptografadas viviam em valores de texto imutáveis que não podem ser apagados | M1 — buffers apagáveis e entrada protegida |
| A área de transferência mantinha segredos copiados indefinidamente | M1 — limpeza automática |
| O cofre inteiro era um único documento reescrito | M3 — armazenamento relacional criptografado |
| O backup não atendia ao padrão de confidencialidade para um arquivo que sai do dispositivo | M4 — contêiner selado |
| A transferência não atendia ao padrão de confiança zero para uma rede não confiável | M4 — sessão pós-quântica autenticada |
| Sem suporte a autenticador, carteira ou passkey | M1, M5 / M6, M7 |

Todo marco posterior remove uma fraqueza concreta do M0 em vez de adicionar um recurso por si só.

---

## 6. Componentes

| Responsabilidade | Papel |
|---------------|------|
| Shell do app | Navegação, locale, tarefas de inicialização, integração com o desktop |
| UI do cofre | Lista de categorias, editor de entradas, linhas de entrada, busca |
| Serviço criptográfico | Acesso à chave do cofre e criptografia por segredo |
| Serviço de bloqueio | Verificação de PIN e estado de bloqueio |
| Pontuação de segurança | Lê apenas o armazenamento de contas |
| Serviços de compra | Compra no aplicativo da plataforma e estado do direito |
| Localização | Catálogos de strings compartilhados para cada idioma suportado |

---

## 7. Security properties

- [x] Um usuário pode criar categorias e entradas, editá-las e movê-las entre categorias.
- [x] As senhas são texto cifrado em repouso e são descriptografadas apenas na revelação.
- [x] O app bloqueia sob demanda e após o período de inatividade configurado.
- [x] O cofre se comporta de forma idêntica nas quatro plataformas distribuídas, com o mesmo modelo de dados.
- [x] Uma compra na loja desbloqueia as superfícies pagas e pode ser restaurada.
- [x] Nenhuma conta é necessária para o uso como convidado.
- [x] Todas as strings visíveis ao usuário existem nos idiomas suportados.

As propriedades do M0 são históricas: descrevem o que foi distribuído, não um novo plano de testes.

---

## 8. Riscos levados para o M1

- A chave do cofre é tão segura quanto o arquivo de armazenamento seguro (o M2 resolve isso).
- O manuseio de segredos depende de texto imutável (o M1 resolve isso).
- As reescritas do documento inteiro arriscam gravações parciais e perda de dados (o M3 resolve isso).
- O caminho de backup é uma lacuna de confidencialidade (o M4 resolve isso).
- O direito é verificado com a loja da plataforma, ou para a build de máquina única contra o
  endpoint de direito do fornecedor. Aceito: não há serviço de licença na frente do cofre, então
  o produto vende conveniência em vez de uma assinatura.

---

## 9. Provenance

Derivado do comportamento distribuído das versões 2.0–2.1 e do histórico público de releases. Identificadores de implementação são omitidos sob o modelo de divulgação no [índice](../documentation-set.md).
