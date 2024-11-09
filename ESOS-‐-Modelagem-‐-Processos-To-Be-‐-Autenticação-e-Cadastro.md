## Autenticação e Cadastro
![image](https://github.com/user-attachments/assets/ab51e894-5214-47a8-9421-e5f2d7b7d741)
### Exibição do Formulário de Login

| Nome da Tarefa                      | Dados de Entrada | Detalhamento do Passo a Passo da Tarefa                                                         | Dados de Saída |
|-------------------------------------|------------------|--------------------------------------------------------------------------------------------------|----------------|
| Exibição do Formulário de Login     | -                | ● Sistema mostra ao E-Commerce um formulário para login                                           | -              |

---
## Se o E-commerce não possui login:

### Exibição do Formulário de Cadastro

| Nome da Tarefa                      | Dados de Entrada | Detalhamento do Passo a Passo da Tarefa                                                         | Dados de Saída |
|-------------------------------------|------------------|--------------------------------------------------------------------------------------------------|----------------|
| Exibição do Formulário de Cadastro  | -                | ● Sistema mostra ao E-Commerce um formulário para cadastro                                        | -              |

### Entrada de Dados

| Nome da Tarefa                      | Dados de Entrada | Detalhamento do Passo a Passo da Tarefa                                                         | Dados de Saída |
|-------------------------------------|------------------|--------------------------------------------------------------------------------------------------|----------------|
| Entrada de Dados                    | -                | ● Sistema preenche informações da loja mencionadas no campo de entrada nos devidos campos da interface | Informações da loja como Nome da loja, CNPJ, email, usuário e senha |

### Validação de Dados

| Nome da Tarefa                      | Dados de Entrada                                | Detalhamento do Passo a Passo da Tarefa                                                                                   | Dados de Saída         |
|-------------------------------------|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|------------------------|
| Validação de Dados                  | Informações da loja como Nome da loja, CNPJ, email, usuário e senha | ● Sistema valida as informações mencionadas no campo de entrada (Verifica se o CNPJ, email são válidos, e se a senha tem todos requisitos necessários) | Confirmação de validação|

### Confirmação de Cadastro

| Nome da Tarefa                      | Dados de Entrada                       | Detalhamento do Passo a Passo da Tarefa                                                                                       | Dados de Saída |
|-------------------------------------|----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|----------------|
| Confirmação de Cadastro             | Informações validadas de cadastro      | ● Sistema recebe as informações validadas;<br> ● Sistema cria um novo cadastro para essa loja;<br> ● Sistema registra na base de dados esse novo usuário | -              |

---
## Se o E-commerce possui login:

### Entrada de Dados

| Nome da Tarefa                      | Dados de Entrada | Detalhamento do Passo a Passo da Tarefa                                                         | Dados de Saída           |
|-------------------------------------|------------------|--------------------------------------------------------------------------------------------------|--------------------------|
| Entrada de Dados                    | -                | ● O e-commerce preenche usuário e senha                                                           | Usuário e senha do e-commerce |

### Validação das Credenciais

| Nome da Tarefa                      | Dados de Entrada            | Detalhamento do Passo a Passo da Tarefa                                                                 | Dados de Saída      |
|-------------------------------------|-----------------------------|----------------------------------------------------------------------------------------------------------------|---------------------|
| Validação das Credenciais           | Usuário e senha do e-commerce| ● Sistema valida o usuário e senha informado pelo e-commerce                                            | Confirmação de validação |

### Recuperação de Senha

| Nome da Tarefa                      | Dados de Entrada | Detalhamento do Passo a Passo da Tarefa                                                                 | Dados de Saída           |
|-------------------------------------|------------------|---------------------------------------------------------------------------------------------------------|--------------------------|
| Recuperação de Senha                | -                | ● E-commerce requisita uma recuperação de senha                                                          | Pedido para recuperação de senha |

### Registro de Atividade

| Nome da Tarefa                      | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída  |
|-------------------------------------|----------------------------|------------------------------------------------------------------------------------------------------------------------------|-----------------|
| Registro de Atividade               | Confirmação de autenticação | ● E-commerce realiza a autenticação;<br> ● Sistema registra a atividade do e-commerce                                            | -               |

