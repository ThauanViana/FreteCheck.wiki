## Cadastrar na Plataforma FreteCheck

| **Campo**              | **Descrição**                                                       |
|------------------------|---------------------------------------------------------------------|
| **Nome**               | Cadastrar na Plataforma FreteCheck                                  |
| **Descrição**          | Permite que uma empresa de e-commerce ou cliente se cadastre na plataforma FreteCheck fornecendo os dados necessários. |
| **Ator**               | E-Commerce, Cliente                                                 |
| **Pré-condição**       | O usuário não deve estar cadastrado previamente no sistema.<br>O usuário deve ter acesso à internet e preencher todas as informações obrigatórias corretamente. |
| **Pós-condição**       | A conta do usuário (empresa de e-commerce ou cliente) é criada com sucesso, permitindo que ele acesse todas as funcionalidades relevantes. |
| **Fluxo Principal**    | 1. O usuário acessa a página de cadastro da plataforma FreteCheck.<br>2. O sistema exibe o formulário de cadastro com os campos obrigatórios: nome, e-mail, senha, CNPJ, CPF, endereço e telefone.<br>3. O usuário preenche todas as informações solicitadas.<br>4. O sistema valida as informações inseridas.<br>5. O sistema verifica se o e-mail ou CNPJ/CPF já estão cadastrados.<br>6. Se as informações forem válidas e exclusivas, o sistema realiza o cadastro e armazena as informações no banco de dados.<br>7. O sistema envia uma notificação de confirmação (e-mail ou SMS) ao usuário com os detalhes do cadastro.<br>8. Fim do Caso de Uso. |
| **Fluxo Alternativo**  | 1. Caso o sistema identifique que o e-mail ou CNPJ/CPF já foram cadastrados anteriormente, uma mensagem de erro será exibida ao usuário.<br>2. O usuário pode tentar com um e-mail ou CNPJ/CPF diferente ou optar por recuperar a senha da conta existente.<br>3. Retorna ao passo 3 do fluxo principal. |
| **Fluxo de Exceção**   | 1. Se o sistema detectar que o e-mail ou o CNPJ/CPF estão em um formato inválido, ou que campos obrigatórios estão em branco, uma mensagem de erro será exibida solicitando correção.<br>2. O usuário corrige as informações e submete novamente o formulário.<br>3. Retorna ao passo 3 do fluxo principal. |
