# Estimação de Complexidade
## Métrica Pontos por Casos de Uso – PUC

### Casos de Uso
![image](https://github.com/user-attachments/assets/9c43e9cd-b8e3-42b2-b0b6-cfe275b81fc5)

### Métrica PUC
| **UC**  | **Tipo de Interação** | **Regras de Negócio** | **Entidades** | **Tipos de Manipulação** | **Total PNAs** | **Coeficiente** | **PA** | **DA** | **PUC** |
|---------|-----------------------|-----------------------|---------------|--------------------------|----------------|-----------------|--------|--------|---------|
| UC1     | Cotar Frete           | 5                     | 2             | 2                        | 1              | 10              | 1      | 10     | 20      | 5,56    |
| UC2     | Acompanhar Encomenda  | 5                     | 1             | 2                        | 1              | 9               | 1      | 9      | 20      | 5       |
| UC3     | Avaliar Entrega        | 5                     | 1             | 2                        | 2              | 10              | 1      | 10     | 20      | 5,56    |
| UC4     | Receber Notificação das Etapas do Envio da Encomenda | 3                     | 1             | 2                        | 1              | 7               | 1      | 7      | 20      | 3,89    |
| UC5     | Realizar Pagamento     | 6                     | 1             | 3                        | 2              | 12              | 1      | 12     | 20      | 6,67    |
| UC6     | Autenticação           | 5                     | 2             | 2                        | 2              | 11              | 1      | 11     | 20      | 6,1     |
| UC7     | Cadastrar na Plataforma | 5                     | 2             | 2                        | 2              | 11              | 1      | 11     | 20      | 6,1     |
| UC8     | Gerar Relatório        | 5                     | 1             | 2                        | 3              | 11              | 1      | 11     | 20      | 6,1     |
| UC9     | Acionar Suporte        | 5                     | 1             | 2                        | 2              | 10              | 1      | 10     | 20      | 5,56    |
| UC10    | Atender Chamados       | 5                     | 1             | 2                        | 3              | 10              | 1      | 10     | 20      | 5,56    |

## Descrição para cada caso de uso
### UC 1: Cotar Frete
Tipo de interação: complexa e média (interação do cliente com interface gráfica e salva o histórico de cotação no banco de dados)
Regras de Negócio: Consultar transportadoras e exibir o menor preço disponível.
Entidades: Transportadora e Frete
Tipo de manipulação: Criar  frete e recebe pontuação.

### UC 2: Acompanhar Encomenda
Tipo de interação: complexa e média (interação do cliente com interface gráfica e consulta o Status da encomenda no banco de dados).
Regras de Negócio: Exibir o status atual da encomenda.
Entidades: Transportadora e Encomenda
Tipo de manipulação: Consultar o ID da encomenda.

### UC 3: Avaliar Entrega
Tipo de interação: complexa e média (interação do cliente com interface gráfica e salva a avaliação no banco de dados)
Regras de Negócio: O cliente deve avaliar a entrega com base em critérios como pontualidade e condição do pacote.
Entidades: Consumidor e Avaliação 
Tipo de manipulação: Inserir avaliação.
### UC 4: Receber Notificação das Etapas do Envio
Tipo de interação: média e simples (Consulta o Banco de dados e envia notificação via API)
Regras de Negócio: Enviar notificações automáticas a cada etapa da entrega.
Entidades: Cliente, Encomenda
Tipo de manipulação: Criar e ler notificações.

### UC 5: Realizar Pagamento
Tipo de interação: Complexa e Media e Simples (interação do cliente com interface gráfica e Consulta a API do banco para realizar o pagamento e guarda o status do pagamento no banco de dados)
Regras de Negócio: cliente deve ser capaz de realizar o pagamento após a cotação.
Entidades: Pagamento, Cliente e Frete
Tipo de manipulação: Realização do pagamento.

### UC 6: Autenticação
Tipo de interação: complexa e média (interação do cliente com interface gráfica e consulta login no banco de dados)
Regras de Negócio: 
Entidades: E-commerce e Suporte Técnico
Tipo de manipulação: Ler login e senha.

### UC 7: Cadastrar na Plataforma
Tipo de interação: complexa e média (interação do cliente com interface gráfica e salva dados de login no banco de dados)
Regras de Negócio: .
Entidades: E-commerce e Suporte Técnico
Tipo de manipulação:  Criar dados da loja (nome, CNPJ, contato).

### UC 8: Gerar Relatório
Tipo de interação: complexa e média (interação do cliente com interface gráfica e consulta os dados do relatório no banco de dados)
Regras de Negócio: 
Entidades: e Relatório, Encomendas, Avaliação
Tipo de manipulação: Ler e Criar relatórios. 

### UC 9: Acionar Suporte
Tipo de interação: complexa e média (interação do cliente com interface gráfica e guardar número do chamado no banco de dados)
Regras de Negócio: E-commerce deve ser capaz de acionar o suporte técnico em caso de problemas.
Entidades: Chamado 
Tipo de manipulação: Criar um chamado de suporte.



### UC 10: Atender Chamados
Tipo de interação: complexa e média (interação do cliente com interface gráfica e consultar número do chamado no banco de dados)
Regras de Negócio: O suporte técnico deve ser capaz de atender os chamados abertos pelas lojas parceiras em até 24 horas
Entidades: Chamado
Tipo de manipulação: Consultar e atualizar chamados.

