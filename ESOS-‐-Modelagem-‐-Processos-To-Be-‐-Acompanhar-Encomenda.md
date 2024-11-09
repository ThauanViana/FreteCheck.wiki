## Acompanhar Encomenda

![image](https://github.com/user-attachments/assets/fb01290c-9981-4e84-90d4-f9f39f5ef64b)
### Acessar FreteCheck na Seção de Acompanhar Encomenda

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Acessar FreteCheck na seção de acompanhar encomenda | Login do Cliente            | ● Cliente acessa a plataforma; <br> ● Cliente vai até a seção de encomendas; <br> ● Cliente visualiza o status atual da encomenda. | Status da encomenda exibido |

### Informa as Encomendas Ativas

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Informa as encomendas ativas                  | Status da encomenda        | ● FreteCheck mostra as informações das encomendas em andamento.                                                               | Lista de encomendas       |

### Selecionar uma Encomenda

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Selecionar uma encomenda                     | Lista de encomendas        | ● Cliente seleciona encomenda dentre a lista.                                                                                | Encomenda selecionada     |

### Consultar API da Transportadora

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Consultar API da transportadora              | Encomenda Selecionada      | ● A API das transportadoras retornará a encomenda selecionada com todas as informações.                                       | Informações da encomenda, como o prazo de entrega |

### Exibir Todas as Informações da Encomenda

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Exibir todas informações da encomenda        | Registros de informações da transportadora | ● Exibir as informações da encomenda, como estimativa de entrega e localização atual.                                         | Status da encomenda para o cliente consultar |

### Visualizar Informações da Encomenda

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Visualizar informações da encomenda          | Informações da encomenda   | ● Cliente consulta e visualiza as informações mais atuais da encomenda selecionada.                                         | Retorna informações da encomenda, como o prazo de entrega |
