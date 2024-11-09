## Autenticação

| **Campo**              | **Descrição**                                                       |
|------------------------|---------------------------------------------------------------------|
| **Nome**               | Autenticação                                                        |
| **Descrição**          | E-Commerce ou Suporte Técnico realiza a autenticação na plataforma do FreteCheck |
| **Ator**               | E-Commerce, Suporte Técnico                                         |
| **Pré-condição**       | E-Commerce ou Suporte técnico precisa estar cadastrado no sistema.  |
| **Pós-condição**       | E-Commerce ou Suporte técnico terão acesso às funções do sistema que exigem autenticação e respectivos tipos, por exemplo, E-commerce terá acesso ao menu da loja onde poderá gerar relatórios, e o suporte técnico acesso ao menu de chamados. |
| **Fluxo Principal**    | 1. Sistema mostra o formulário de login;<br>2. E-Commerce ou suporte técnico fornece as informações de usuário e senha;<br>3. Sistema valida as informações;<br>4. Sistema autentica o usuário que está realizando o login;<br>5. Fim do caso de uso. |
| **Fluxo Alternativo**  |                                                                     |
| **Fluxo de Exceção**   | 3.1 – Informações inválidas.<br>3.1.1 – Retorna ao passo 2.         |
