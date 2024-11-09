## Atender Chamado

| **Campo**              | **Descrição**                                                       |
|------------------------|---------------------------------------------------------------------|
| **Nome**               | Atender Chamado                                                     |
| **Descrição**          | Registrar e gerenciar chamados de suporte dos usuários relacionados à cotação e rastreamento de frete. |
| **Ator**               | Equipe de Suporte                                                   |
| **Pré-condição**       | O chamado deve ser criado previamente pelo usuário.                 |
| **Pós-condição**       | O chamado é registrado e o usuário recebe uma resposta sobre a resolução. |
| **Fluxo Principal**    | 1. O suporte acessa a interface de chamados no FreteCheck.<br>2. O sistema exibe a lista de chamados pendentes.<br>3. O suporte seleciona um chamado para atendimento.<br>4. O sistema apresenta os detalhes do chamado.<br>5. O suporte analisa a solicitação e realiza as ações necessárias (como resposta, solução ou encaminhamento).<br>6. O suporte registra a solução e fecha o chamado.<br>7. O sistema notifica o usuário sobre a conclusão do chamado.<br>8. Fim do Caso de Uso. |
| **Fluxo Alternativo**  | 5.1 - Se a solução não for imediata, o suporte pode solicitar mais informações ao usuário.<br>5.1.1 - O usuário responde com as informações adicionais.<br>5.1.2 - O suporte continua com a análise. |
| **Fluxo de Exceção**   | 3.1 - O chamado não pode ser encontrado.<br>3.1.1 - O suporte busca novamente ou verifica o histórico de chamados.<br>3.1.2 - Se o problema persistir, o suporte informa ao usuário sobre a situação. |
