## Objetivo
Esta seção tem como objetivo detalhar e especificar o modelo e o formato dos dados utilizados como entrada e saída das operações da interface de serviço do FreteCheck

## Especificação dos Esquemas de Mensagens dos Serviços
### Mensagem Serviço CEP

| **Atributo**  | **Tipo**  |
|---------------|-----------|
| CEP           | String    |
| Status        | String    |
| Cidade        | String    |
| Estado        | String    |

---

### Mensagem Serviço Cotações

| **Atributo**  | **Tipo**  |
|---------------|-----------|
| Origem        | String    |
| Destino       | String    |
| Peso          | float     |
| Dimensões     | double    |
| Transportadora| String    |
| Prazo         | int       |
| Valor         | double    |

---

### Mensagem Serviço Avaliação

| **Atributo**  | **Tipo**  |
|---------------|-----------|
| Id_Pedido     | int       |
| Nota          | int       |
| Comentário    | String    |
| Status        | String    |
| Mensagem      | String    |

---

### Mensagem Serviço Pagamento

| **Atributo**      | **Tipo**  |
|-------------------|-----------|
| Id_Pedido         | int       |
| Valor             | double    |
| Método_Pagamento  | enum      |
| Status            | String    |
| Mensagem          | String    |

---

### Mensagem Serviço Mensageria

| **Atributo**     | **Tipo**  |
|------------------|-----------|
| Email Destinatário | String   |
| Assunto           | String   |
| Corpo             | String   |
| Status            | String   |
| Mensagem          | String   |

---

### Mensagem Serviço Chamados

| **Atributo**  | **Tipo**  |
|---------------|-----------|
| Id_Chamado    | int       |
| Status        | String    |
| Mensagem      | String    |

---

### Mensagem Serviço Relatórios

| **Atributo**  | **Tipo**  |
|---------------|-----------|
| Id_Loja       | int       |
| Mensagem      | String    |

---

### Mensagem Serviço Transportadora

| **Atributo**  | **Tipo**  |
|---------------|-----------|
| Nome          | String    |
| CNPJ          | String    |

---

### Mensagem Serviço E-commerce

| **Atributo**  | **Tipo**  |
|---------------|-----------|
| Nome          | String    |
| CNPJ          | String    |
| Senha         | String    |

---

### Mensagem Serviço Cliente

| **Atributo**  | **Tipo**  |
|---------------|-----------|
| Email         | String    |

---

### Mensagem Serviço Suporte Técnico

| **Atributo**  | **Tipo**  |
|---------------|-----------|
| Nome          | String    |
| CPF           | String    |
| Senha         | String    |
 