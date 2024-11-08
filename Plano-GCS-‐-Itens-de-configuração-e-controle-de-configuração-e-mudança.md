## Itens de Configuração

| **Item**                           | **Descrição**                                                  |
|------------------------------------|----------------------------------------------------------------|
| Código-Fonte                       | Incluem todos os arquivos de código-fonte do projeto          |
| Modelo Features (LPS)              | Gerenciar as funcionalidades do sistema                       |
| Modelo BPMN                        | Diagrama que descreve o modelo de negócio                     |
| Serviços candidatos                | Elementos que serão utilizados para integração                |
| Testes                             | Definições e especificações dos testes a serem realizados.    |
| Serviços API´s                     | Descreve como as API’s irão interagir entre si                |
| Plano de monitoramento de serviço  | Descrição de como o sistema será monitorado                   |
| Plano GCS                          | Plano de Gestão com as atividades que serão executadas no projeto |
| Canva                              | Ferramenta visual com descrição das etapas do projeto         |


## Identificação dos itens de configuração

| **Acrônimo** | **Significado**                                      |
|--------------|------------------------------------------------------|
| LPS          | Modelo Features (LPS)                                |
| BPMN         | Modelo BPMN                                          |
| SVCA         | Serviços Candidatos                                  |
| TEST         | Especificações dos testes a serem realizados         |
| SAPI         | Serviços de API’s                                    |
| PMDS         | Plano de monitoramento de Serviço                    |
| PGCS         | Plano de Gestão de Configuração de Software          |
| CANVA        | Ferramenta visual com descrição das etapas do projeto|


## Armazenamento dos Itens de Configuração

O ambiente onde os ICs serão armazenados será o Github, seguindo o modelo do Processo de Gestão que contém as seguintes etapas, uma pasta para cada etapa:  

•	Iniciação – Canva;  

•	Planejamento – Requisitos/Estimativas;  

•	Execução – Modelagem;  

•	Monitoramento – Fase de Teste;  

•	Encerramento – Homologação.

## Controle de Configuração e Mudança
### Processo de Solicitações de Mudança
O controle de versionamento será realizado através da plataforma github, onde todos os desenvolvedores serão obrigados a subirem pull requests, de forma que possamos validar as alterações necessárias, para que só subam após a revisão e aprovação de dois devs. Assim poderemos realizar o controle de mudanças na branch master e realizar deploys com gestão. 
###	Controle de Versionamento
Utilizaremos o Git para realizar o controle de versionamento, de maneira que, cada dev poderá a partir da branch master, consiga criar novas branchs, realizar alterações, realizar merge entre branchs, possamos também ver o histórico e realizar rollback caso necessário. 

