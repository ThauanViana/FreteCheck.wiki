## Acompanhar Encomenda
| **Campo**              | **Descrição**                                                       |
|------------------------|---------------------------------------------------------------------|
| **Nome**               | Acompanhar Encomenda                                                |
| **Descrição**          | Cliente visualiza informações sobre prazo de entrega de sua encomenda |
| **Ator**               | Cliente e transportadora                                            |
| **Pré-condição**       | Ter uma entrega ativa                                               |
| **Pós-condição**       | Informações sobre a entrega, como estimativa do prazo de entrega   |
| **Fluxo Principal**    | 1. Cliente acessa a função de acompanhar encomenda;<br>2. Sistema informa ao cliente a lista de encomendas que ele pode acompanhar;<br>3. Cliente seleciona a encomenda desejada;<br>4. Sistema consulta APIs de transporte;<br>5. Sistema informa ao cliente informações como localização atual, estimativa de entrega e etc.;<br>6. Fim do Caso de uso. |
| **Fluxo Alternativo**  | Não aplicável.                                                      |
| **Fluxo de Exceção**   | Não aplicável.                                                      |
