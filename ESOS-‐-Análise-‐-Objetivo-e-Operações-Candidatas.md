## Objetivo
Identificar operações candidatas dos processos to be, identificar operações candidatas dos fluxos principais e alternativos dos casos de uso, analisar as operações candidatas, identificar os serviços candidatos do FreteCheck, distribuir os serviços identificados nas camadas de serviços: tarefa, entidade e utilitários e fazer a análise de GAP dos serviços candidatos

## Identificação de Operações Candidatas: Processo To Be

### **Solicitar cotação de frete**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Exibe formulário                                |
| Valida CEP                                      |
| Consulta transportadoras                        |
| Exibe cotações                                  |



### **Acompanhar encomenda**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Seleciona encomendas                            |
| Exibe lista de encomendas                       |
| Exibe encomenda                                 |



### **Receber notificação**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Seleciona encomenda                             |
| Envia e-mail                                    |



### **Autenticação**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Busca cadastro por CPF                          |
| Valida credenciais                              |
| Realiza login                                   |



### **Cadastro**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Busca cadastro por CPF                          |
| Valida credenciais                              |
| Finaliza cadastro                               |



### **Gerar relatório de performance da loja**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Busca encomendas por id da loja                 |
| Calcula métricas de desempenho                  |
| Gera PDF                                        |



### **Avaliar entrega**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Exibe formulário de avaliação                   |
| Insere avaliação                                |
| Exibe avaliação                                 |



### **Acionar suporte**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Exibe formulário do chamado                     |
| Insere chamado                                  |
| Gera número de protocolo                        |
| Envia e-mail                                    |
| Exibe chat                                      |



### **Atender chamados de suporte**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Seleciona chamados                              |
| Exibe chat                                      |



### **Realizar pagamento**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Redireciona para o E-Commerce                   |
| Recebe confirmação do pagamento                 |

## Identificação de Operações Candidatas: Casos de Uso

### **Caso de Uso: Cotar Frete**
#### **Operação Candidata – Fluxo Principal**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Exibe formulário                                |
| Valida CEP                                      |
| Consulta transportadoras                        |
| Exibe cotações                                  |



### **Caso de Uso: Acompanhar Encomenda**
#### **Operação Candidata – Fluxo Principal**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Seleciona encomendas                            |
| Exibe lista de encomendas                       |
| Exibe encomenda                                 |



### **Caso de Uso: Receber notificação das etapas**
#### **Operação Candidata – Fluxo Principal**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Seleciona preferência de notificação            |
| Envia e-mail                                    |

#### **Operação Candidata – Fluxo Principal**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Seleciona preferência de notificação            |
| Envia SMS                                       |



### **Caso de Uso: Avaliar entrega**
#### **Operação Candidata – Fluxo Principal**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Exibe formulário de avaliação                   |
| Insere avaliação                                |
| Exibe avaliação                                 |



### **Caso de Uso: Realizar pagamento**
#### **Operação Candidata – Fluxo Principal**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Redireciona para o E-Commerce                   |
| Recebe pagamento                                |



### **Caso de Uso: Gerar Relatórios**
#### **Operação Candidata – Fluxo Principal**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Busca encomendas por id da loja                 |
| Calcula métricas de desempenho                  |
| Gera PDF                                        |



### **Caso de Uso: Cadastrar na plataforma**
#### **Operação Candidata – Fluxo Principal**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Busca cadastro por CNPJ                         |
| Verifica existência de cadastro                 |
| Finaliza cadastro                               |

#### **Operação Candidata – Fluxo Alternativo**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Busca cadastro por CNPJ                         |
| Verifica existência de cadastro                 |
| Exibe CNPJ já cadastrado                        |



### **Caso de Uso: Atender chamado**
#### **Operação Candidata – Fluxo Principal**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Exibe lista de chamados                         |
| Exibe chat                                      |



### **Caso de Uso: Acionar suporte**
#### **Operação Candidata – Fluxo Principal**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Exibe formulário do chamado                     |
| Insere chamado                                  |
| Gera número de protocolo                        |
| Envia e-mail                                    |
| Exibe chat                                      |

