## Realizar pagamento

| **Campo**              | **Descrição**                                                       |
|------------------------|---------------------------------------------------------------------|
| **Nome**               | Realizar pagamento                                                  |
| **Descrição**          | Cliente realiza o pagamento de um frete                             |
| **Ator**               | Cliente, E-Commerce                                                 |
| **Pré-condição**       | Ter uma encomenda que não foi paga                                  |
| **Pós-condição**       | Notificação com pagamento realizado com sucesso                     |
| **Fluxo Principal**    | 1. Cliente seleciona a opção de pagamento;<br>2. Sistema redireciona o cliente para o site de E-Commerce para ele realizar o pagamento;<br>3. Cliente seleciona a opção de pagamento e realiza o pagamento;<br>4. E-Commerce consulta a API do banco para realizar/validar o pagamento;<br>5. E-Commerce retorna ao cliente que o pagamento foi realizado com sucesso;<br>6. Sistema recebe a confirmação do pagamento e percentual em cima do valor;<br>7. Fim do caso de uso. |
| **Fluxo Alternativo**  |                                                                     |
| **Fluxo de Exceção**   | 4.1 – Pagamento recusado pela API do banco.<br>4.1.1 – Sistema informa o cliente sobre o erro.<br>4.1.2 – Retorna ao passo 3. |
