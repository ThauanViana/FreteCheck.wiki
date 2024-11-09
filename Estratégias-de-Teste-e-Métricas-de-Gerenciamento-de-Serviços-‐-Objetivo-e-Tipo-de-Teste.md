## Objetivo
Tem como objetivo listar os requisitos que serão testados, recomendando e descrevendo as estratégias a serem empregadas nesses testes.

## Tipos de teste

### Tipo de Teste: Teste de Integração

| **Descrição**           | **Detalhes**                                                                                       |
|-------------------------|---------------------------------------------------------------------------------------------------|
| **Objetivo do Teste**   | Verificar a comunicação e interação entre os serviços internos do FreteCheck e com sistemas externos, como o banco de dados e APIs de transportadoras. |
| **Técnica**             | Utilizar testes que simulem chamadas entre diferentes serviços para confirmar que os dados são transmitidos e recebidos corretamente. |
| **Critério de Finalização** | Sucesso na troca de dados entre todos os serviços integrados, sem perda de dados ou erros de conexão. |

---

### Tipo de Teste: Teste de Performance

| **Descrição**           | **Detalhes**                                                                                       |
|-------------------------|---------------------------------------------------------------------------------------------------|
| **Objetivo do Teste**   | Avaliar o tempo de resposta e a eficiência dos serviços do FreteCheck sob carga normal e condições extremas. |
| **Técnica**             | Realizar testes de carga e estresse aplicando um número crescente de requisições simultâneas para monitorar a capacidade do sistema. |
| **Critério de Finalização** | O serviço deve manter o tempo de resposta dentro do SLA estabelecido (por exemplo, menos de 2 segundos para respostas), mesmo sob alta carga. |

---

### Tipo de Teste: Teste End to End

| **Descrição**           | **Detalhes**                                                                                       |
|-------------------------|---------------------------------------------------------------------------------------------------|
| **Objetivo do Teste**   | Validar o funcionamento do fluxo completo do sistema, simulando uma jornada do usuário, como realizar uma cotação de frete até a confirmação do pagamento. |
| **Técnica**             | Testar o sistema desde a entrada de dados até a conclusão final, incluindo todos os passos intermediários. |
| **Critério de Finalização** | Todos os passos do fluxo devem ser executados sem falhas, garantindo que o usuário consiga realizar a operação com sucesso e que os dados fluam corretamente entre os serviços. |

