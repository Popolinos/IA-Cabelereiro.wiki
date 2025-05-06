![image](https://github.com/user-attachments/assets/1fb5b2fb-145c-4ab1-a374-a2b7ca9919d9)

## Identificação - UC01 – Login do Cabeleireiro
### Função - Autenticar o cabeleireiro no sistema
### Atores - Cabeleireiro
### Pré-condição - Tela de login exibida; cabeleireiro já cadastrado
### Pós-condição - Sessão do cabeleireiro iniciada; acesso liberado ao gerenciamento de feedbacks e liberado para dar inicio a tela de seleção de gênero
### Fluxo principal - 
### 1.	Cabeleireiro acessa a tela de login.
### 2.	Informa usuário e senha.
### 3.	Sistema valida as credenciais.
### 4.	Sistema redireciona para o painel principal.
### Fluxo Alternativo - A1: Cabeleireiro erra a senha 4 vezes → sistema envia link de recuperação por e-mail → retorna ao fluxo principal após reset.
### Fluxo Exceção - E1: Credenciais inválidas → sistema exibe mensagem de erro e solicita nova tentativa (até 3 tentativas)
##

## Identificação - UC02 – Selecionar Gênero
### Função - Filtrar modelos de corte por gênero (masculino/feminino).
### Atores - Cliente
### Pré-condição - Página de seleção de gênero disponível.
### Pós-condição - Filtro aplicado; lista de modelos atualizada.
### Fluxo principal - 
### 1.	Cliente acessa a tela de seleção de gênero.
### 2.	Escolhe “Masculino” ou “Feminino”.
### 3.	Sistema aplica filtro e exibe modelos compatíveis
### Fluxo Alternativo - A1: Cliente muda de opinião e seleciona outro gênero → sistema atualiza filtro.
### Fluxo Exceção - E1: Falha na aplicação do filtro (erro de rede) → sistema exibe mensagem de retry.
##

## Identificação - UC03 – Selecionar Modelo de Corte
### Função - Permitir ao cliente escolher um modelo de corte dentre os filtrados.
### Atores - Cliente
### Pré-condição - Gênero selecionado (UC02) e galeria carregada.
### Pós-condição - Modelo salvo para a próxima etapa.
### Fluxo principal - 
### 1.	Cliente navega pela galeria de modelos.
### 2.	Clica em um modelo.
### 3.	Sistema destaca o modelo e armazena a escolha.
### Fluxo Alternativo - A1: Cliente revê modelos anteriores → muda seleção → sistema atualiza escolha.
### Fluxo Exceção - E1: Imagem do modelo não carrega → sistema exibe placeholder e oferece retry.
##

## Identificação - UC04 – Capturar Imagens do Cliente
### Função - Obter 4 fotos do cliente para a simulação.
### Atores - Cabeleireiro
### Pré-condição - Modelo selecionado (UC03); câmera/módulo de captura conectado
### Pós-condição - Quatro imagens de qualidade armazenadas no sistema.
### Fluxo principal - 
### 1.	Cabeleireiro acessa o módulo de captura.
### 2.	Orienta o cliente e tira a primeira foto.
### 3.	Repete para os ângulos necessários (frontal, laterais).
### 4.	Sistema valida qualidade (resolução, iluminação) e armazena.
### Fluxo Alternativo - A1: Foto de baixa qualidade → sistema solicita re-tirada imediatamente.
### Fluxo Exceção - E1: Falha na câmera → exibe erro e encerra UC, retornando ao menu principal.
##

## Identificação - UC05 – Simular Corte (IA)
### Função - Processar as fotos e o modelo para gerar simulação
### Atores - Módulo de IA
### Pré-condição - Fotos capturadas (UC04) e modelo definido (UC03).
### Pós-condição - Imagens simuladas prontas para exibição.
### Fluxo principal - 
### 1.	Sistema envia fotos + metadados de modelo ao Módulo de IA.
### 2.	IA processa e retorna imagens simuladas.
### 3.	Sistema armazena e exibe as simulações.
### Fluxo Alternativo - A1: Cliente solicita variação de cor/textura antes do processamento → sistema ajusta parâmetros e reinicia UC05.
### Fluxo Exceção - E1: Erro no processamento da IA → sistema exibe mensagem de falha e sugere reenvio.
##

## Identificação - UC06 – Avaliar Simulação
### Função - Permitir ao cliente aprovar ou rejeitar a simulação.
### Atores - Cliente
### Pré-condição - Simulações exibidas (UC05).
### Pós-condição - Feedback registrado; caminho subsequente decidido.
### Fluxo principal - 
### 1.	Cliente visualiza as imagens simuladas.
### 2.	Clica em “Gostei” ou “Não gostei” e faz um feedback.
### 3.	Sistema registra a resposta e direciona o fluxo:
### •	“Não gostei” → UC07 (Solicitar Novo Modelo).
### •	“Gostei” → UC08 (Confirmação do Corte).
### Fluxo Alternativo - A1: Cliente solicita variação de cor/textura antes do processamento → sistema ajusta parâmetros e reinicia UC05.
### Fluxo Exceção - E1: Erro no processamento da IA → sistema exibe mensagem de falha e sugere reenvio.
##

## Identificação - UC07 – Solicitar Novo Modelo
### Função - Capturar referência de corte que não está no banco.
### Atores - Cliente
### Pré-condição - Simulações exibidas (UC05).
### Pós-condição - Solicitação registrada para análise pelo cabeleireiro.
### Fluxo principal - 
### 1.	Cliente clica em “Solicitar Novo Modelo”.
### 2.	Sistema exibe formulário de upload/link + descrição.
### 3.	Cliente insere URL/imagem e comenta.
### 4.	Sistema associa a solicitação ao registro do cliente e notifica o cabeleireiro.
### Fluxo Alternativo - A1: Cliente edita a referência antes do envio → sistema atualiza campos em tempo real.
### Fluxo Exceção - E1: Arquivo inválido (tamanho/formato) → sistema rejeita e mostra requisitos.
##

## Identificação - UC08 – Gerenciar Feedbacks
### Função - Analisar feedbacks e aprovar ou rejeitar pedidos de novos modelos
### Atores - Cabeleireiro
### Pré-condição - Solicitação disponível (UC06 e UC07).
### Pós-condição - Modelo incluído no banco (se aprovado) ou não incluido (se recusado), o cliente é informado em ambos os casos
### Fluxo principal - 
### 1.	Cabeleireiro acessa “Gerenciar Feedbacks”.
### 2.	Visualiza lista de pedidos pendentes.
### 3.	Seleciona uma solicitação e visualiza referência.
### 4.	Clica em “Aprovar” ou “Rejeitar” e insere justificativa, se for o caso.
### 5.	Sistema atualiza status e notifica o cliente.
### Fluxo Alternativo - A1: Cabeleireiro solicita mais detalhes ao cliente antes de decidir → sistema abre canal de chat interno.
### Fluxo Exceção - E1: Erro de comunicação com o Banco de Dados → sistema exibe alerta e pede retry.