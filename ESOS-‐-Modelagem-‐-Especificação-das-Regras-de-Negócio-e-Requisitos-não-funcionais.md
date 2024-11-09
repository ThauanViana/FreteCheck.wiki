## Especificação das Regras de Negócio
1. Apenas usuários autenticados (clientes, e-commerce e suporte técnico) podem acessar as funcionalidades da plataforma. O login deve ser realizado com login e senha válidos.

2.	O cliente deve poder definir suas preferências de notificação (e-mail ou SMS). O sistema deve enviar notificações de acordo com essas preferências em todas as etapas do processo de entrega.

3.	O e-commerce deve poder gerar relatórios de vendas e performance em períodos selecionados. O sistema deve permitir a filtragem por datas e tipos de relatório (ex: avaliação de clientes).

 
4.	O sistema deve permitir diferentes métodos de pagamento (PIX, cartão de débito, cartão de crédito). O pagamento deve ser confirmado tanto para o cliente quanto para o e-commerce.

5.	O cliente pode avaliar a entrega após a conclusão. O sistema deve registrar a avaliação no histórico do e-commerce e processar a média das avaliações para cada transportadora.

## Especificação de Requisitos não funcionais

1. **RNF01 Segurança**: O sistema deve garantir a proteção dos dados pessoais dos usuários (clientes, e-commerces e suporte técnico), utilizando criptografia para armazenamento de senhas e transações financeiras. Deve seguir os padrões da LGPD.

2. **RNF02 Desempenho**: O sistema deve ser capaz de processar as cotações e atualizações de status de encomendas em menos de 5 segundos, garantindo uma resposta rápida e sem atrasos, mesmo em períodos de alta demanda.

3. **RNF03 Confiabilidade**: O sistema deve estar disponível 99,9% do tempo, minimizando downtime, e deve realizar backups automáticos de dados diariamente para evitar perda de informações em caso de falhas.

4. **RNF04 Interoperabilidade**: O FreteCheck deve ser capaz de se integrar com APIs de múltiplas transportadoras de forma eficiente e compatível, garantindo que as atualizações de status e as cotações de frete sejam precisas e consistentes entre diferentes fornecedores.

5. **RNF05 Escalabilidade**: O FreteCheck deve ser escalável, capaz de lidar com o crescimento no número de usuários e transações sem comprometer o desempenho.

6. **RNF06 Técnicas de desenvolvimento**: O sistema deve ser desenvolvido seguindo as melhores práticas de DevOps para garantir a estabilidade e a rapidez no desenvolvimento de novas funcionalidades.

