## Cotar Frete

![image](https://github.com/user-attachments/assets/8d17336e-4165-4ccf-b909-0903014bca5f)
### Acesso à Seção de Cotação de Frete

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Acesso à Seção de Cotação de Frete            | Número da encomenda        | ● O cliente seleciona um produto no E-Commerce; <br> ● O Cliente acessa a seção de cotar frete do E-Commerce.                | -                         |

### Preenchimento da Cotação

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Preenchimento da cotação                      | Endereço de origem e destino | ● O Cliente preenche o formulário de cotação de frete; <br> ● Insere informações como endereço de origem e destino da entrega; <br> ● Seleciona a opção de “Calcular Frete”. | Dados de frete preenchidos e prontos para consulta |

### Consulta o FreteCheck

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Consulta o FreteCheck                         | Dados de frete preenchidos | ● O E-commerce recebe as informações inseridas pelo cliente no formulário de frete; <br> ● O E-commerce repassa essas informações ao FreteCheck por meio de uma API. | Requisição para validação do frete |

### Validação das Informações do Frete

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Validação das Informações do Frete           | Requisição para validação do frete | ● O FreteCheck recebe a requisição do E-Commerce; <br> ● O FreteCheck valida as informações dessa requisição; <br> ● Caso inválidas, devolve a resposta de “Informações inválidas” ao E-commerce; <br> ● Caso válidas, prossegue para a consulta de APIs de transportadoras. | Validação bem-sucedida das informações de frete |

### Consulta APIs de Transporte

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Consulta APIs de Transporte                   | Informações do frete (endereço origem, destino, tipo do produto) | ● O FreteCheck consulta APIs de transporte utilizando como parâmetros as informações do frete (endereço origem e destino, tipo de produto); | Requisição às APIs de transporte, contendo informações do frete |

### Retorno das Informações do Frete

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Retorno das Informações do Frete             | Resultados das APIs de transporte | ● FreteCheck compila os dados recebidos; <br> ● Repassa para o E-Commerce todas as informações referentes a cotação, como preço e prazo de entrega. | Informações compiladas sobre o frete |

### Exibição de Informações do Frete

| Nome da Tarefa                                | Dados de Entrada           | Detalhamento do Passo a Passo da Tarefa                                                                                     | Dados de Saída            |
|-----------------------------------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------|---------------------------|
| Exibição de Informações do Frete             | Resultados das APIs de transporte | ● O E-commerce exibe informações de preço e prazo na interface. <br> ● Usuário visualiza opções, incluindo transportadora, preço e prazo. <br> ● Pode escolher uma opção. | Opções prontas para seleção |
