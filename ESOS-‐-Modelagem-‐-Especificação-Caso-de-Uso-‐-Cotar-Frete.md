## Cotar Frete
| **Campo**              | **Descrição**                                                       |
|------------------------|---------------------------------------------------------------------|
| **Nome**               | Cotar Frete                                                         |
| **Descrição**          | Inserir informações para cotação de um frete                        |
| **Ator**               | Cliente                                                             |
| **Pré-condição**       | Ter um produto para realizar a cotação                              |
| **Pós-condição**       | Informações sobre o frete, como prazo de entrega e preços          |
| **Fluxo Principal**    | 1. Cliente acessa a função de cotar frete do FreteCheck.<br>2. Sistema requisita informações do produto, endereço de destino e de origem.<br>3. Sistema valida as informações.<br>4. Sistema consulta APIs de transporte.<br>5. Sistema informa ao cliente informações do frete como preço e prazo de entrega.<br>6. Fim do Caso de Uso. |
| **Fluxo Alternativo**  | Não aplicável.                                                      |
| **Fluxo de Exceção**   | 3.1 - Informações inválidas<br>3.1.1 - Retorna ao passo 2           |
