## Especificação das Interfaces dos Serviços

### Interface Serviço CEP

| **Operação**   | **Input**     | **Output**   |
|----------------|---------------|--------------|
| Validar CEP    | CEP: String   | Status: boolean |

---

### Interface Serviço Cotações

| **Operação**       | **Input**               | **Output**        |
|--------------------|-------------------------|-------------------|
| Consultar Transportadoras | Cotação: Cotação      | Cotações: List<Cotação> |
| Exibir cotação     | Cotações: List<Cotação> | void              |

---

### Interface Serviço Conta

| **Operação**       | **Input**             | **Output**      |
|--------------------|-----------------------|-----------------|
| Validar CNPJ       | CNPJ: String          | Status: boolean |
| Inserir Cadastro   | Cadastro: Cadastro    | Status: Boolean |

---

### Interface Serviço Avaliação

| **Operação**           | **Input**             | **Output**      |
|------------------------|-----------------------|-----------------|
| Exibir formulário da avaliação | void                | Avaliação: Avaliação |
| Inserir Avaliação      | Avaliação: Avaliação  | Status: Boolean |
| Exibir Avaliação       | Avaliação: Avaliação  | void            |

---

### Interface Serviço Pagamento

| **Operação**           | **Input**           | **Output**      |
|------------------------|---------------------|-----------------|
| Redirecionar para E-commerce | Produto: Produto  | Status: boolean |
| Inserir Pagamento      | Valor: Double       | Status: boolean |

---

### Interface Serviço Mensageria

| **Operação**         | **Input**          | **Output**      |
|----------------------|--------------------|-----------------|
| Enviar notificação   | Mensagem: String   | void            |

---

### Interface Serviço Chamados

| **Operação**       | **Input**           | **Output**      |
|--------------------|---------------------|-----------------|
| Exibir Chat        | void                | Id_chamado      |
| Inserir chamado    | Id_chamado: String  | Mensagem: String|
| Listar chamados    | void                | Chamado: List<Chamado> |

---

### Interface Serviço PDF

| **Operação**       | **Input**         | **Output**     |
|--------------------|-------------------|----------------|
| Gerar PDF          | Dados: String     | PDF: PDF       |

---

### Interface Serviço Gerar Relatório

| **Operação**           | **Input**         | **Output**     |
|------------------------|-------------------|----------------|
| Calcular Métricas de desempenho | Dados: String   | Relatório: Relatório |

---

### Interface Serviço Autentificação

| **Operação**       | **Input**          | **Output**      |
|--------------------|--------------------|-----------------|
| Exibir formulário para autentificação | void          | Credenciais: String |
| Validar credenciais | Credenciais: String | Status: Boolean |
