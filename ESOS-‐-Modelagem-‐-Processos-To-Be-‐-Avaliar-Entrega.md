## Avaliar Entrega

![image](https://github.com/user-attachments/assets/e0e6a61a-d9ca-4f7b-a0bd-939fbfcfc641)

### Acesso à Seção de Avaliação da Encomenda

| Nome da Tarefa                                  | Dados de Entrada          | Detalhamento do Passo a Passo da Tarefa                                                                                                 | Dados de Saída                   |
|-------------------------------------------------|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| Acesso à Seção de Avaliação da Encomenda        | Número da encomenda       | 1. O cliente faz login na plataforma do FreteCheck.                                                                                       | Avaliação processada e armazenada |
|                                                 |                           | 2. O cliente navega até a seção de "Minhas Encomendas".                                                                                  |                                  |
|                                                 |                           | 3. O cliente localiza a encomenda que deseja avaliar.                                                                                    |                                  |
|                                                 |                           | 4. O cliente clica na opção de "Avaliar Entrega".                                                                                        |                                  |

### Avalia a Entrega

| Nome da Tarefa                                  | Dados de Entrada          | Detalhamento do Passo a Passo da Tarefa                                                                                                 | Dados de Saída                   |
|-------------------------------------------------|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| Avalia a Entrega                                | Escala de avaliação (estrelas) | 1. O cliente visualiza as opções de avaliação (estrelas e campo para comentários).                                                    | Feedback do cliente sobre a entrega |
|                                                 |                           | 2. O cliente seleciona a quantidade de estrelas que representa sua avaliação.                                                           |                                  |
|                                                 |                           | 3. O cliente escreve comentários adicionais, se desejar.                                                                                |                                  |
|                                                 |                           | 4. O cliente clica no botão "Enviar Avaliação".                                                                                         |                                  |

### Notificação ao Cliente sobre Finalização da Entrega

| Nome da Tarefa                                  | Dados de Entrada          | Detalhamento do Passo a Passo da Tarefa                                                                                                 | Dados de Saída                   |
|-------------------------------------------------|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| Notificação ao Cliente sobre Finalização da Entrega | Status da entrega          | 1. O sistema verifica que a entrega foi concluída.                                                                                      | Notificação enviada ao cliente  |
|                                                 |                           | 2. O sistema envia uma notificação ao cliente informando que a entrega foi finalizada.                                                   |                                  |
|                                                 |                           | 3. A notificação inclui um link ou botão para que o cliente acesse a opção de avaliar a entrega.                                         |                                  |
|                                                 |                           | 4. O cliente é direcionado à seção de avaliação ao clicar na notificação.                                                               |                                  |

### Exibição do Menu de Avaliação

| Nome da Tarefa                                  | Dados de Entrada          | Detalhamento do Passo a Passo da Tarefa                                                                                                 | Dados de Saída                   |
|-------------------------------------------------|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| Exibição do Menu de Avaliação                   | Solicitação de avaliação do cliente | 1. O cliente acessa a seção de avaliação da entrega.                                                                                      | Menu de avaliação exibido para o cliente |
|                                                 |                           | 2. O sistema carrega e exibe o menu de avaliação.                                                                                        |                                  |
|                                                 |                           | 3. O menu apresenta uma escala de estrelas (de 1 a 5) para o cliente escolher.                                                          |                                  |
|                                                 |                           | 4. O menu inclui um campo para o cliente deixar comentários adicionais.                                                                  |                                  |
|                                                 |                           | 5. O cliente visualiza as instruções sobre como realizar a avaliação.                                                                   |                                  |

### Registro da Avaliação da Entrega

| Nome da Tarefa                                  | Dados de Entrada          | Detalhamento do Passo a Passo da Tarefa                                                                                                 | Dados de Saída                   |
|-------------------------------------------------|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| Registro da Avaliação da Entrega                | Avaliação escolhida (número de estrelas) | 1. O cliente seleciona a quantidade de estrelas.                                                                                          | Feedback salvo para análise futura |
|                                                 |                           | 2. O cliente, se desejar, preenche o campo de comentários.                                                                                |                                  |
|                                                 |                           | 3. O cliente confirma a avaliação clicando no botão "Enviar".                                                                            |                                  |

### Processamento da Avaliação

| Nome da Tarefa                                  | Dados de Entrada          | Detalhamento do Passo a Passo da Tarefa                                                                                                 | Dados de Saída                   |
|-------------------------------------------------|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| Processamento da Avaliação                      | Avaliação recebida (estrelas e comentários) | 1. O sistema recebe a avaliação do cliente.                                                                                               | Relatórios gerados sobre a avaliação |
|                                                 |                           | 2. O sistema armazena a avaliação no banco de dados.                                                                                     |                                  |
|                                                 |                           | 3. O sistema calcula a média das avaliações, se aplicável.                                                                               |                                  |
|                                                 |                           | 4. O sistema notifica as partes relevantes (equipe de logística, atendimento ao cliente) sobre a nova avaliação.                         |                                  |
|                                                 |                           | 5. O sistema pode gerar relatórios de feedback para análise.                                                                             |                                  |

