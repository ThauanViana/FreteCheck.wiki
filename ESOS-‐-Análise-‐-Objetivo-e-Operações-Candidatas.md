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

---

### **Acompanhar encomenda**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Seleciona encomendas                            |
| Exibe lista de encomendas                       |
| Exibe encomenda                                 |

---

### **Receber notificação**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Seleciona encomenda                             |
| Envia e-mail                                    |

---

### **Autenticação**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Busca cadastro por CPF                          |
| Valida credenciais                              |
| Realiza login                                   |

---

### **Cadastro**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Busca cadastro por CPF                          |
| Valida credenciais                              |
| Finaliza cadastro                               |

---

### **Gerar relatório de performance da loja**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Busca encomendas por id da loja                 |
| Calcula métricas de desempenho                  |
| Gera PDF                                        |

---

### **Avaliar entrega**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Exibe formulário de avaliação                   |
| Insere avaliação                                |
| Exibe avaliação                                 |

---

### **Acionar suporte**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Exibe formulário do chamado                     |
| Insere chamado                                  |
| Gera número de protocolo                        |
| Envia e-mail                                    |
| Exibe chat                                      |

---

### **Atender chamados de suporte**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Seleciona chamados                              |
| Exibe chat                                      |

---

### **Realizar pagamento**
| **Operação Candidata**                          |
|-------------------------------------------------|
| Redireciona para o E-Commerce                   |
| Recebe confirmação do pagamento                 |

