## Objetivo
Tem por objetivo manter os serviços em operação e assegurar que as políticas e SLAs definidas estejam sendo respeitadas, conforme as seguintes métricas, alertas e incidentes:

---
### Serviço: Serviço de Cotações

### Operação: Consultar transportadoras, exibir cotação

---
### 2.1 Métricas

| **Métrica**                                   | **Descrição**                                                                 |
|-----------------------------------------------|-------------------------------------------------------------------------------|
| **Métrica 1: Tempo de Resposta**              | Mede o tempo médio de resposta de uma solicitação de cotação.                 |
| **Métrica 2: Taxa de Erros de Solicitação**   | Calcula o número de requisições que falham ao obter a cotação.               |
| **Métrica 3: Número de Cotações Processadas por Minuto** | Avalia o volume de cotações processadas em um intervalo de tempo para garantir a escalabilidade. |
| **Métrica 4: Tempo de Latência de Conexão com APIs de Transportadoras** | Monitora o tempo de resposta das APIs de transportadoras para identificar gargalos. |

---

### 2.2 Alertas

| **Alerta**                                      | **Condição de Ativação**                                                   |
|-------------------------------------------------|---------------------------------------------------------------------------|
| **Alerta 1: Alerta de Tempo de Resposta**       | Ativado se o tempo de resposta médio ultrapassar 1 segundo.                |
| **Alerta 2: Alerta de Taxa de Erros**           | Disparado quando a taxa de erro de solicitações atinge 5% ou mais em um intervalo de 10 minutos. |
| **Alerta 3: Alerta de Volume Processado**       | Ativado se o número de cotações processadas por minuto cair abaixo do mínimo esperado. |
| **Alerta 4: Alerta de Latência com APIs**       | Disparado quando a latência de conexão com transportadoras ultrapassa 1,5 segundos. |

---

### 2.3 Incidentes

| **Incidente**                                   | **Causa Possível**                                                          |
|-------------------------------------------------|-------------------------------------------------------------------------------|
| **Incidente 1: Tempo de Resposta Alto**        | Tempo de resposta superior ao SLA, possivelmente por sobrecarga do serviço. |
| **Incidente 2: Taxa de Erros Elevada**         | Aumento nas falhas de requisições, que pode ser causado por erro na integração ou falha na lógica de cotação. |
| **Incidente 3: Volume Processado Baixo**       | Queda no número de cotações processadas, possivelmente indicando um gargalo no sistema. |
| **Incidente 4: Latência Alta com APIs de Transportadoras** | Latência elevada ao acessar dados das transportadoras, afetando a experiência do usuário. |

---

### 2.4 Ações Corretivas

| **Ação Corretiva**                               | **Descrição**                                                                 |
|--------------------------------------------------|-------------------------------------------------------------------------------|
| **Ação Corretiva 1: Otimização de Carga**        | Redistribuir requisições ou aumentar a capacidade dos servidores para melhorar o tempo de resposta. |
| **Ação Corretiva 2: Investigação e Correção de Erros** | Analisar logs para identificar e resolver causas de erro nas requisições.     |
| **Ação Corretiva 3: Escalonamento de Recursos**  | Aumentar os recursos temporariamente se houver um pico de solicitações inesperado. |
| **Ação Corretiva 4: Configuração de Cache**      | Implementar cache para dados de transportadoras e reduzir a dependência direta de chamadas às APIs. |
