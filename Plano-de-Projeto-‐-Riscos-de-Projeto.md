## Identificação de Riscos

| **ID**  | **Descrição do Risco**                                                              | **Fonte do Risco**       |
|---------|-------------------------------------------------------------------------------------|--------------------------|
| R01     | Mudança de Requisitos do Projeto                                                   | Equipe                   |
| R02     | Indisponibilidade nas APIs das transportadoras                                      | Software                 |
| R03     | Atraso nas entregas das etapas do projeto                                          | Cronograma               |
| R04     | Falta de qualificação da equipe                                                    | Equipe                   |
| R05     | Problemas na qualidade do software                                                 | Experiência com tecnologia |
| R06     | Falta de Alinhamento com os Stakeholders                                           | Equipe                   |
| R07     | Falta de Escalabilidade para o software                                            | Software                 |
| R08     | Risco de Dependência Tecnológica, exemplo: só ter experiência com AWS              | Experiência com tecnologia |
| R09     | Falhas de Segurança                                                                 | Software                 |
| R10     | Escopo mal definido                                                                | Requisitos               |
| R11     | Falta de budget                                                                     | Orçamento                |

## Análise Qualitativa  
| **ID Risco** | **Probabilidade**       | **Impacto**            |
|--------------|-------------------------|------------------------|
| R01          | <span style="color:red">Alta Importância</span>  | <span style="color:red">Alta Importância</span>   |
| R02          | Médio Importância       | <span style="color:red">Alta Importância</span>   |
| R03          | Médio Importância       | <span style="color:red">Alta Importância</span>   |
| R04          | Médio Importância       | <span style="color:red">Alta Importância</span>   |
| R05          | Baixo Importância       | Médio Importância      |
| R06          | Médio Importância       | <span style="color:red">Alto Importância</span>   |
| R07          | Médio Importância       | Médio Importância      |
| R08          | <span style="color:red">Alto Importância</span> | Médio Importância      |
| R09          | Baixa Importância       | <span style="color:red">Alto Importância</span>   |
| R10          | Médio Importância       | <span style="color:red">Alto Importância</span>   |
| R11          | Baixa Importância       | <span style="color:red">Alto Importância</span>   |

## Ações de Mitigação Probabilidade
| Id Risco | Plano de Mitigação | Causa |
|----------|---------------------|-------|
| R01      | Acompanhamento regular com o mentor do projeto (Professora) | Falta da experiência da equipe |
| R02      | Realizar um levantamento e análise detalhada das APIs e sistemas externos para verificar a compatibilidade técnica. | APIs externas mal desenvolvidas |
| R03      | Reuniões regulares para alinhar o desenvolvimento, designar responsável para acompanhar o andamento das atividades. | Falta de planejamento ou mudança nos requisitos |
| R04      | Treinamentos regulares para a equipe sobre novas tecnologias e tendências. | Alocação de perfis da equipe mal feita. |
| R05      | Treinamentos para a equipe, usar frameworks de testes automatizados | Falta da experiência da equipe |
| R06      | Agendar reuniões periódicas com os stakeholders para garantir que todos estejam cientes do progresso, dificuldades e próximas entregas. | Má comunicação do time desenvolvedor |
| R07      | Desde o início, projetar o sistema para ser modular e escalável, com base em microserviços ou arquiteturas serverless. | Uso de tecnologias ultrapassadas que dificultam a escalabilidade. |
| R08      | Treinamentos regulares para a equipe sobre novas tecnologias e tendências. | Falta da experiência da equipe |
| R09      | Contratar consultorias de cybersegurança. | Sistemas com falhas de segurança |
| R10      | Workshops de Definição de Escopo e reuniões regulares com os StackHolders | Falta de experiência da equipe e projeto mal definido. |
| R11      | Planejamento de Custos Detalhado. | Cronograma mal definido. |


##	 Ações de Mitigação Impacto
| Id Risco | Plano de Mitigação |
|----------|---------------------|
| R01      | Realizar reuniões periódicas com toda a equipe de desenvolvimento, de forma a esclarecer dúvidas quanto a escopo de forma recorrente |
| R02      | Retirar transportadoras das opções de frete enquanto as APIs estão fora do ar, de forma a não impactar o cliente final. |
| R03      | Realizar checkpoints de progresso com os Stakeholders, de forma a avisá-los sobre possíveis atrasos de forma antecipada. |
| R04      | Ter Tech Leads experientes e presentes em todas as equipes de tecnologia, assim como líderes treinados para lidar com equipes de tecnologia. Ter uma equipe de arquitetura de software experiente, de forma a desenhar a infraestrutura de maneira sólida e resiliente |
| R05      | Remodelar partes importantes do projeto. |
| R06      | Realizar checkpoints de progresso com os Stakeholders, a fim de alinhar escopo. |
| R07      | Remodelar arquitetura de software do projeto. |
| R08      | Fazer cursos In Company a fim de capacitar o time em curto prazo. |
| R09      | Contratar pen-testers e especialistas em cybersecurity. |
| R10      | Realizar checkpoints de progresso com os Stakeholders, a fim de alinhar escopo. |
| R11      | Reuniões com Stakeholders para alinhar budget. |

##	Ações de Contingência
| Id Risco | Plano de Contingência |
|----------|------------------------|
| R01      | Manter documentação atualizada e um processo de controle de mudanças com análise de impacto e aprovação pelos stakeholders. |
| R02      | Definir backup para as APIs de cotação de frete, que possam ser ativados em caso de falhas contínuas na integração principal. |
| R03      | Negociar novo prazo com o Stakeholder e se atentar aos novos custos do projeto. |
| R04      | Contratação de novos colaboradores mais experientes, assim como a expansão da rede de talentos da empresa. |
| R06      | Realizar reuniões regulares, usar uma ferramenta de gerenciamento de projetos para visibilidade e definir um ponto de contato direto para atualizações. |
| R08      | Capacitar a equipe em tecnologias alternativas e desenvolver uma arquitetura modular para facilitar futuras migrações. |
| R10      | Validar o escopo com stakeholders, documentar requisitos detalhados e formalizar um processo para solicitações de mudança no escopo. |

