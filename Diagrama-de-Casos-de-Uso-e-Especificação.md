![image](https://github.com/user-attachments/assets/1fb5b2fb-145c-4ab1-a374-a2b7ca9919d9)

### Identificação - UC01 – Login do Cabeleireiro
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
