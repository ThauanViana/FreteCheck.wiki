## Realizar Pagamento

![image](https://github.com/user-attachments/assets/2e26b7dc-6f47-4489-bf08-5088f255d804)

### Fazer Login no Sistema

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Fazer login no sistema                        | Dados de login             | ● Cliente deve haver cadastro na plataforma; <br> ● Cliente deve preencher os campos com os dados de login.               | Login Realizado           |

### Insere Dados para Calcular Cotação

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Insere dados para calcular cotação            | Login do usuário           | ● Cliente deve inserir dados, como CEP.                                                                                     | CEP para calcular o valor do frete |

### Consultar API das Transportadoras

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Consultar API das transportadoras            | CEP do destinatário        | ● FreteCheck consultará as APIs das transportadoras parceiras para verificar o valor de cada cotação. <br> ● A API das transportadoras retornará à cotação para o valor da encomenda. | Valores cotação de frete para cada transportadora |

### Selecionar a Cotação da Encomenda

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Selecionar a cotação da encomenda            | Consulta de APIs das transportadoras | ● Cliente deve selecionar a encomenda que quer enviar ou receber.                                                           | Valor de frete a ser pago, selecionado |

### Direciona Cliente para Fazer o Pagamento

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Direciona Cliente para fazer o pagamento     | Código do pedido de encomenda | ● FreteCheck direcionará o cliente para o site de e-commerce que contém o produto do cliente. <br> ● FreteCheck informará o sistema do e-commerce sobre o pagamento que o cliente pretende efetuar. | Registro para efetuar pagamento |

### Consultar API do Banco

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Consultar API do Banco                       | Registro para efetuar pagamento | ● E-commerce receberá o registro para efetuar pagamento do cliente. <br> ● E-commerce chamará a API do banco que o cliente selecionar para efetuar o pagamento. | Retorna a API do banco    |

### Realizar Pagamento

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Realizar Pagamento                           | API do Banco               | ● Cliente coloca seus dados bancários. <br> ● Cliente realiza o pagamento.                                                  | Código do pagamento efetuado |

### Confirmação do Pagamento

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Confirmação do pagamento                     | Ticket com dados do pagamento | ● Cliente recebe a confirmação do pagamento pela API do banco.                                                                | Confirmação do pagamento  |

### Recebe Pagamento do Banco

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Recebe pagamento do banco                    | Confirmação da transação realizada | ● Após confirmar que o cliente realizou o pagamento, o banco efetuará o pagamento para o E-commerce.                       | Confirmação do pagamento para o E-commerce |

### Recebe Percentual do Pagamento

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Recebe percentual do pagamento               | Ticket com dados do pagamento para o E-commerce | ● FreteCheck recebe percentual do pagamento que o banco realizou para o E-commerce                                          | Confirmação do pagamento para o FreteCheck |
