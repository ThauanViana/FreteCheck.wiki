## Receber Notificação
![image](https://github.com/user-attachments/assets/4dc274a8-0258-430f-9129-89310cc85594)
### Exibição do Formulário de Login

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Exibição do Formulário de Login               | Nenhum                     | ● FreteCheck mostra ao E-Commerce um formulário para login.                                                                  | Formulário de login exibido |

### Se o E-Commerce Não Possui Login:

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Exibição do Formulário de Cadastro           | Nenhum                     | ● FreteCheck mostra ao E-Commerce um formulário para cadastro.                                                                | Formulário de cadastro exibido |

### Entrada de Dados

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Entrada de dados                              | Informações da loja        | ● Sistema preenche informações da loja mencionadas no campo de entrada nos devidos campos da interface.                    | Informações da loja como Nome da loja, CNPJ, email, usuário e senha |

### Validação de Dados

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Validação de dados                            | Informações da loja        | ● Sistema valida as informações mencionadas no campo de entrada (Verifica se o CNPJ, email são válidos, e se a senha tem todos requisitos necessários). | Confirmação de validação  |

### Confirmação de Cadastro

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Confirmação de cadastro                      | Informações validadas de cadastro | ● Sistema recebe as informações validadas; <br> ● Sistema cria um novo cadastro para essa loja; <br> ● Sistema registra na base de dados esse novo usuário. | Cadastro confirmado e registrado |

### Se o E-Commerce Possui Login:

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Entrada de dados                              | Usuário e senha             | ● O e-commerce preenche usuário e senha.                                                                                     | Usuário e senha do e-commerce |

### Validação das Credenciais

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Validação das credenciais                    | Usuário e senha do e-commerce | ● Sistema valida o usuário e senha informado pelo e-commerce.                                                                 | Confirmação de validação  |

### Recuperação de Senha

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Recuperação de senha                         | Nenhum                     | ● E-commerce requisita uma recuperação de senha.                                                                             | Pedido para recuperação de senha |

### Registro de Atividade

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Registro de atividade                        | Confirmação de autenticação | ● E-commerce realiza a autenticação; <br> ● Sistema registra a atividade do e-commerce.                                       | Atividade registrada      |
