## Receber Notificação
![image](https://github.com/user-attachments/assets/9c873201-4c91-4a58-abb2-23be4f1ba39b)
### Atualiza Status da Encomenda

| Nome da Tarefa                        | Dados de Entrada       | Detalhamento do Passo a Passo da Tarefa                                                                                                                       | Dados de Saída             |
|---------------------------------------|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------|
| Atualiza Status da Encomenda          | Informações da entrega | ● Transportadora recebe atualizações do processo de entrega da encomenda;<br> ● Transportadora atualiza as informações e devolve para o e-commerce.            | Status atual da entrega    |

### Verifica Preferência de Notificação

| Nome da Tarefa                        | Dados de Entrada       | Detalhamento do Passo a Passo da Tarefa                                                                                                                         | Dados de Saída                     |
|---------------------------------------|------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------|
| Verifica Preferência de Notificação   | Status atualizado      | ● E-commerce recebe o status atualizado da encomenda;<br> ● E-commerce verifica a forma de notificação que o cliente prefere;<br> ● E-commerce leva para a próxima etapa o status atualizado e a preferência de notificação. | Status atualizado e preferência de notificação |

### Envia Notificação via SMS ou Email

| Nome da Tarefa                        | Dados de Entrada                     | Detalhamento do Passo a Passo da Tarefa                                                                                                                                              | Dados de Saída                         |
|---------------------------------------|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|
| Envia Notificação via SMS ou Email    | Status atualizado e preferência de notificação | • Condensa a mensagem no meio de preferência do cliente (SMS ou Email);<br> • Envia a mensagem.                                                                                      | Mensagem com o status via SMS ou Email |

### Confirma o Envio da Notificação

| Nome da Tarefa                        | Dados de Entrada             | Detalhamento do Passo a Passo da Tarefa                                                   | Dados de Saída      |
|---------------------------------------|------------------------------|-------------------------------------------------------------------------------------------|---------------------|
| Confirma o Envio da Notificação       | Mensagem com o status atualizado | • O sistema verifica a mensagem e confirma o envio dela.                                  | Mensagem definitiva |

### Receber Notificação da Encomenda

| Nome da Tarefa                        | Dados de Entrada              | Detalhamento do Passo a Passo da Tarefa                                                                  | Dados de Saída             |
|---------------------------------------|-------------------------------|---------------------------------------------------------------------------------------------------------|----------------------------|
| Receber Notificação da Encomenda     | Notificação com o status atualizado | • Cliente recebe a notificação do status atualizado através do seu método de preferência, SMS ou email.  | -                          |

