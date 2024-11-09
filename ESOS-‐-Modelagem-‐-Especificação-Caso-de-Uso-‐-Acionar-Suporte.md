## Acionar Suporte

| **Campo**              | **Descrição**                                                       |
|------------------------|---------------------------------------------------------------------|
| **Nome**               | Acionar Suporte                                                     |
| **Descrição**          | Permitir que o usuário entre em contato com a equipe de suporte para solucionar dúvidas ou problemas relacionados ao uso do FreteCheck. |
| **Ator**               | Usuário                                                             |
| **Pré-condição**       | O usuário deve estar logado na plataforma FreteCheck.               |
| **Pós-condição**       | O chamado de suporte é registrado e o usuário recebe uma confirmação. |
| **Fluxo Principal**    | 1. O usuário acessa a opção de "Acionar Suporte" no FreteCheck.<br>2. O sistema solicita que o usuário descreva o problema ou dúvida.<br>3. O usuário insere as informações necessárias e envia o chamado.<br>4. O sistema confirma o recebimento do chamado e gera um número de protocolo.<br>5. O sistema notifica o usuário sobre o prazo estimado para resposta.<br>6. Fim do Caso de Uso. |
| **Fluxo Alternativo**  | 2.1 - Se o usuário não souber como descrever o problema, o sistema oferece sugestões de categorias de problemas comuns.<br>2.1.1 - O usuário seleciona uma categoria e o sistema exibe perguntas orientativas.<br>2.1.2 - O usuário responde às perguntas e, em seguida, envia o chamado. |
| **Fluxo de Exceção**   | 3.1 - O sistema não consegue registrar o chamado devido a um erro técnico.<br>3.1.1 - O sistema informa ao usuário sobre o erro e sugere tentar novamente mais tarde.<br>3.1.2 - O usuário pode optar por enviar um e-mail direto para a equipe de suporte como alternativa. |
