## Realizar Pagamento

![image](https://github.com/user-attachments/assets/69ac8d63-93f3-4e3b-8499-f00d08eaa1f0)

### Fazer login no sistema

| Nome da Tarefa                  | Dados de Entrada    | Detalhamento do Passo a Passo da Tarefa                                                                                                                                      | Dados de Saída     |
|----------------------------------|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Fazer login no sistema           | Dados de login      | • Cliente deve haver cadastro na plataforma.<br> • Cliente deve preencher os campos com os dados de login.                                                                  | Login Realizado    |

###  Fazer a cotação da encomenda

| Nome da Tarefa                  | Dados de Entrada                     | Detalhamento do Passo a Passo da Tarefa                                                                                                                                        | Dados de Saída    |
|----------------------------------|--------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|
| Fazer a cotação da encomenda     | Consulta de APIs das transportadoras | ● Cliente deve selecionar a encomenda que quer enviar ou receber.<br> ● A API das transportadoras retornará a cotação para o valor da encomenda.                                | Encomenda cotada  |

###  Direciona Cliente para fazer o pagamento

| Nome da Tarefa                              | Dados de Entrada            | Detalhamento do Passo a Passo da Tarefa                                                                                                                                              | Dados de Saída          |
|--------------------------------------------|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|
| Direciona Cliente para fazer o pagamento   | Código do pedido de encomenda | ● Fretecheck direcionará o cliente para o site de e-commerce que contém o produto do cliente.<br> ● Fretecheck informará o sistema do e-commerce sobre o pagamento que o cliente pretende efetuar. | Registro para efetuar pagamento |

###  Consultar API do Banco

| Nome da Tarefa                 | Dados de Entrada                | Detalhamento do Passo a Passo da Tarefa                                                                                                                                              | Dados de Saída    |
|---------------------------------|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|
| Consultar API do Banco         | Registro para efetuar pagamento  | ● E-commerce receberá o registro para efetuar pagamento do cliente.<br> ● E-commerce chamará a API do banco que o cliente selecionar para efetuar o pagamento.                      | Retorna a API do banco |

###  Realizar Pagamento

| Nome da Tarefa         | Dados de Entrada | Detalhamento do Passo a Passo da Tarefa                                                                                                                     | Dados de Saída            |
|------------------------|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Realizar Pagamento     | API do Banco     | ● Cliente coloca seus dados bancários.<br> ● Cliente realiza o pagamento.                                                                                  | Código do pagamento efetuado |

###  Confirmação do pagamento

| Nome da Tarefa              | Dados de Entrada       | Detalhamento do Passo a Passo da Tarefa                                                                                                                              | Dados de Saída        |
|-----------------------------|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| Confirmação do pagamento    | Ticket com dados do pagamento | ● Cliente recebe a confirmação do pagamento pela API do banco.                                                                                                        | Confirmação do pagamento |

### Recebe pagamento do banco

| Nome da Tarefa                      | Dados de Entrada                | Detalhamento do Passo a Passo da Tarefa                                                                                                                                 | Dados de Saída                         |
|-------------------------------------|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|
| Recebe pagamento do banco           | Confirmação da transação realizada | ● Após confirmar que o cliente realizou o pagamento, o banco efetuará o pagamento para o E-commerce.                                                                  | Confirmação do pagamento para o E-commerce |

###  Recebe percentual do pagamento

| Nome da Tarefa                    | Dados de Entrada                        | Detalhamento do Passo a Passo da Tarefa                                                                                                                             | Dados de Saída                       |
|------------------------------------|-----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------|
| Recebe percentual do pagamento     | Ticket com dados do pagamento para o E-commerce | ● FreteCheck recebe percentual do pagamento que o banco realizou para o E-commerce                                                                                  | Confirmação do pagamento para o FreteCheck |
