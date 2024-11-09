## Cotar Frete

![image](https://github.com/user-attachments/assets/03b5ef6e-d458-489e-9d7d-d18fb369cfa5)
### Acesso à Seção de Cotação de Frete

| Nome da Tarefa                    | Dados de Entrada         | Detalhamento do Passo a Passo da Tarefa                                                                                                                                                           | Dados de Saída                     |
|------------------------------------|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Acesso à Seção de Cotação de Frete | Número da encomenda      | • O cliente faz login na plataforma do FreteCheck.<br> • O cliente navega até a seção de "Minhas Encomendas".<br> • O cliente localiza a encomenda que deseja avaliar.<br> • O cliente clica na opção de "Avaliar Entrega". | Avaliação processada e armazenada  |

### Preenchimento dos Dados de Cotação de Frete

| Nome da Tarefa                    | Dados de Entrada          | Detalhamento do Passo a Passo da Tarefa                                                                                                                                                          | Dados de Saída                            |
|------------------------------------|---------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|
| Preenchimento dos Dados de Cotação de Frete | Endereço de origem        | • Acessa o formulário de cotação.<br> • Preenche endereço de origem.<br> • Preenche endereço de destino.<br> • Insere peso e dimensões.<br> • Seleciona tipo de serviço.<br> • Revisar dados.<br> • Clica em "Calcular Frete". | Dados de frete preenchidos e prontos para consulta |

### Validação das Informações do Frete

| Nome da Tarefa                     | Dados de Entrada         | Detalhamento do Passo a Passo da Tarefa                                                                                                                                                           | Dados de Saída                        |
|-------------------------------------|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------|
| Validação das Informações do Frete  | Requisição de validação   | • Inicia a validação ao calcular a cotação.<br> • Envia requisições para as APIs.<br> • Recebe informações sobre preços e prazos.<br> • Verifica consistência e validade dos dados.               | Validação bem-sucedida das informações de frete |

### Exibição de Informações sobre Frete

| Nome da Tarefa                         | Dados de Entrada                    | Detalhamento do Passo a Passo da Tarefa                                                                                                                                  | Dados de Saída                     |
|----------------------------------------|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Exibição de Informações sobre Frete    | Resultados das APIs de transporte   | • Compila os dados recebidos.<br> • Exibe informações de preço e prazo na interface.<br> • Usuário visualiza opções, incluindo transportadora, preço e prazo.<br> • Pode escolher uma opção. | Opções prontas para seleção        |
