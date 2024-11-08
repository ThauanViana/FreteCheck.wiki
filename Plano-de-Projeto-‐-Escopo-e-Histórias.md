## Objetivo do documento
Esta sessão tem como objetivo detalhar documentar o planejamento geral do projeto FreteCheck. Além de descrever os processos necessários para o desenvolvimento do sistema, incluindo a definição de escopo, a identificação de requisitos funcionais e não funcionais, a estruturação das atividades de projeto, e o gerenciamento dos riscos. 

## Coletar Requisitos do Projeto

### HISTÓRIAS DE USUÁRIO
| **ID** | **Descrição de Histórias**                                                                |
|--------|-------------------------------------------------------------------------------------------|
| H1     | Como empresa de e-commerce, devo ser capaz de cadastrar minha loja no sistema            |
| H2     | Como empresa de e-commerce, devo ser capaz de gerar relatórios das entregas da minha loja |
| H3     | Como consumidor, devo ser capaz de realizar cotações de frete                            |
| H4     | Como consumidor, devo ser capaz de avaliar entregas                                      |
| H5     | Como consumidor, devo ser capaz de acompanhar encomendas                                 |
| H6     | Como empresa de e-commerce, devo ser capaz de acompanhar encomendas dos meus clientes     |
| H7     | Como consumidor, devo ser capaz de receber notificações das minhas entregas              |
| H8     | Como empresa de e-commerce ou suporte técnico, devo ser capaz de autenticar no sistema    |
| H9     | Como empresa de e-commerce, devo ser capaz de acionar o suporte técnico.                 |
| H10    | Como suporte técnico, devo ser capaz de atender os chamados das empresas de e-commerce   |
| H11    | Como consumidor, devo ser capaz de realizar pagamento do frete da encomenda.             |
---

### CRITÉRIOS DE ACEITE DAS HISTÓRIAS

| **ID** | **Descrição de Histórias**                                                                 |
|--------|--------------------------------------------------------------------------------------------|
| H1     | O sistema deve permitir o cadastro de empresas de e-commerce com dados como nome da loja, CNPJ, endereço, e dados de contato. |
| H2     | O sistema deve permitir à empresa de e-commerce gerar relatórios detalhados contendo informações como, histórico de fretes, e avaliações de entrega. |
| H3     | O sistema deve permitir ao consumidor realizar cotações de frete, inserindo dados como origem, destino, peso, e dimensões da encomenda. |
| H4     | O sistema deve permitir ao consumidor avaliar as entregas com base em critérios como pontualidade, condição da encomenda, e atendimento. |
| H5     | O sistema deve permitir ao consumidor acompanhar o status das suas encomendas em tempo real, com atualizações automáticas. |
| H6     | O sistema deve permitir à empresa de e-commerce acompanhar o status das encomendas dos seus clientes, fornecendo status das entregas em andamento. |
| H7     | O sistema deve enviar notificações automáticas ao consumidor sobre atualizações importantes no status das suas entregas, como saída para entrega, entrega concluída, etc. |
| H8     | O sistema deve permitir que empresas de e-commerce e suporte técnico façam login usando um nome de usuário e senha válidos. O sistema deve garantir a autenticação segura, utilizando protocolos como HTTPS e criptografia de senhas. |
| H9     | O sistema deve permitir que empresas de e-commerce acessem uma interface de suporte técnico onde possam criar novos chamados, descrevendo o problema ou a dúvida. O sistema deve confirmar o recebimento do chamado e fornecer um número de protocolo para acompanhamento. |
| H10    | O sistema deve permitir que o suporte técnico visualize todos os chamados abertos, ordenando-os por prioridade, data de abertura ou tipo de problema. O sistema deve permitir que o suporte técnico interaja com os chamados, respondendo às dúvidas ou resolvendo problemas, e deve registrar o histórico de atendimento no sistema. |
| H11    | O sistema deve permitir direcionar o consumidor para o site do e-commerce para realizar o pagamento do frete da sua encomenda. |
---
### Requisitos não funcionais
| **ID**  | **Descrição**                                                                                      |
|---------|----------------------------------------------------------------------------------------------------|
| RNF1    | Disponibilidade de 99,9% de uptime do sistema                                                      |
| RNF2    | O sistema deve utilizar MFA (multi-factor authentication) para autenticação dos usuários           |
| RNF3    | O sistema deve suportar pelo menos 5000 usuários logados simultaneamente                            |
| RNF4    | O plano de DR (Disaster Recovery) deve permitir a restauração completa do sistema em até 4 horas após uma falha catastrófica |
| RNF5    | O Sistema deve ser acessível via dispositivos móveis e desktop.                                    |
| RNF6    | O código fonte do projeto deve seguir princípios de design SOLID e utilizar TDD (Test-driven Development) |
| RNF7    | A gestão de mudanças deve ser realizada de forma a priorizar o Rollback em caso de falhas (não priorizar correções, o que pode piorar a falha e impactar o usuário final) |

