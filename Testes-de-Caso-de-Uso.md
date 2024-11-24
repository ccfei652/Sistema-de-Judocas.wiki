# Caso de uso E1 - Adicionar Aluno

## Tabela de Cenários
| **Cenários** | **Fluxos**                        | **Fluxo Alternativo**             |
|-------------------------|-----------------------------------|------------------------------------|
| **Cenário 1**             | Fluxo principal  | -  |
| **Cenário 2**              | Fluxo principal   | 6a. - Dados inválidos foram fornecidos |
| **Cenário 3**              | Fluxo principal | 6b. - Dados obrigatórios não foram fornecidos |

## Tabela de Decisão

| **Cenário**           | **1**                               | **2**                                                             | **3**                                                            |
|------------------------|---------------------------------------|---------------------------------------------------------------------|-------------------------------------------------------------------|
| **Dados do Aluno**     | Válidos                              | Inválidos                                                           | Incompletos                                                        |
| **Pós-condição**       | O sistema emite a carteira de filiado | O Sistema informa que dados inválidos foram fornecidos e solicita correção. |O Sistema informa que dados obrigatórios não foram fornecidos e solicita inserção.  |

# Caso de Uso E4 - Buscar Aluno

## Tabela de Cenários
| **Cenários** | **Fluxos**            | **Fluxo Alternativo**             |
|--------------|-----------------------|------------------------------------|
| **Cenário 1** | Fluxo principal       | -                                  |
| **Cenário 2** | Fluxo principal       | 4.a - O Sistema não encontrou nenhum Aluno com os dados informados |

## Tabela de Decisão
| **Cenário**       | **1**                          | **2**                          |
|-------------------|--------------------------------|-------------------------------|
| **Dados Fornecidos**| Válidos                       | Inválidos      |
| **Pós-condição**  | Retorna lista de possíveis alunos | Informa que nenhum aluno foi encontrado  |

# Caso de Uso E2 – Atualizar Aluno

## Tabela de Cenários
| **Cenários** | **Fluxos**            | **Fluxo Alternativo**             |
|--------------|-----------------------|------------------------------------|
| **Cenário 1** | Fluxo principal       | -                                  |
| **Cenário 2** | Fluxo principal       | 3.a - O Secretário não sabe o número de registro do Aluno |
| **Cenário 3** | Fluxo principal       | 6.a - Dados inválidos foram fornecidos|
| **Cenário 4** | Fluxo principal       | 6.b - Dados obrigatórios não foram fornecidos|

## Tabela de Decisão
| **Cenário**           | **1**                              | **2**                                 | **3**                                   | **4**                                   |
|-----------------------|------------------------------------|---------------------------------------|----------------------------------------|----------------------------------------|
| **Nº de Registro do Aluno**| Indicado | Não Indicado                          | Indicado | Indicado|
| **Dados do Aluno**     | Válidos                           | Válido                                | 	Inválidos                   | Incompleto      |
| **Pós-condição**       | Atualiza os dados do aluno       | Lista de alunos de acordo com a busca | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios|

# Caso de Uso E5 - Adicionar Professor

## Tabela de Cenários
| **Cenários** | **Fluxos**            | **Fluxo Alternativo**             |
|--------------|-----------------------|------------------------------------|
| **Cenário 1** | Fluxo principal       | -                                  |
| **Cenário 2** | Fluxo principal       | 4.4.a - O Sistema não encontra nenhum Professor|
| **Cenário 3** | Fluxo principal       | 7.a - Dados inválidos foram fornecidos|
| **Cenário 4** | Fluxo principal       | 7.b - Dados obrigatórios não foram fornecidos|

## Tabela de Decisão
| **Cenário**            | **1**                              | **2**                                       | **3**                                 | **4**                                    |
|------------------------|------------------------------------|---------------------------------------------|---------------------------------------|------------------------------------------|
| **Professor já filiado**| Sim                              | Não                                         | Sim                                   | Sim                                      |
| **Dados do Professor**  | Válidos                           | Não Informado                               | Inválidos                             | Incompletos                              |
| **Pós-condição**        | Cadastro concluído               | Sistema informa que não encontrou professor | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios |

# Caso de Uso E8 - Buscar Professor

## Tabela de Cenários
| **Cenários** | **Fluxos**            | **Fluxo Alternativo**             |
|--------------|-----------------------|------------------------------------|
| **Cenário 1** | Fluxo principal       | -                                  |
| **Cenário 2** | Fluxo principal       | 4.a O Sistema não encontrou nenhum Professor com os dados informados |

## Tabela de Decisão
| **Cenário**            | **1**                        | **2**                                                   |
|------------------------|------------------------------|--------------------------------------------------------|
| **Dados Fornecidos**    | Válidos                      | Inválidos   |
| **Pós-condição**        | Retorna lista de professores | Informa que nenhum professor foi encontrado           |

# Caso de Uso E6 – Atualizar Professor

## Tabela de Cenários
| **Cenários** | **Fluxos**            | **Fluxo Alternativo**             |
|--------------|-----------------------|------------------------------------|
| **Cenário 1** | Fluxo principal       | -                                  |
| **Cenário 2** | Fluxo principal       | 3.a  O Secretário não sabe o número de registro do Professor |
| **Cenário 3** | Fluxo principal       | 6.a - Dados inválidos foram fornecidos|
| **Cenário 4** | Fluxo principal       | 6.b - Dados obrigatórios não foram fornecidos |

## Tabela de Decisão
| **Cenário**               | **1**                              | **2**                                      | **3**                                   | **4**                                   |
|---------------------------|------------------------------------|--------------------------------------------|----------------------------------------|----------------------------------------|
|**Nº de Registro do Professor** | Indicado | Não indicado                               | Indicado | Indicado |
| **Dados do Professor**     | Válidos | Válido                                     | Inválidos                         | Incompletos   |
| **Pós-condição**           | Atualiza os dados do professor   | Lista de professores de acordo com a busca | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios|

# Caso de Uso E9 - Adicionar Entidade

## Tabela de Cenários
| **Cenários** | **Fluxos**            | **Fluxo Alternativo**             |
|--------------|-----------------------|------------------------------------|
| **Cenário 1** | Fluxo principal       | -                                  |
| **Cenário 2** | Fluxo principal       | 5.a - Dados inválidos foram fornecidos |
| **Cenário 3** | Fluxo principal       | 5.b - Dados obrigatórios não foram fornecidos |

## Tabela de Decisão
| **Cenário**            | **1**                              | **2**                                  | **3**                                  |
|------------------------|------------------------------------|----------------------------------------|----------------------------------------|
| **Dados da Entidade**   | Válidos                           | Inválidos                        | Incompletos      |
| **Pós-condição**        | Cadastro concluído               | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios|

# Caso de Uso E12 - Buscar Entidade

## Tabela de Cenários
| **Cenários** | **Fluxos**            | **Fluxo Alternativo**             |
|--------------|-----------------------|------------------------------------|
| **Cenário 1** | Fluxo principal       | -                                  |
| **Cenário 2** | Fluxo principal       | 4.a - O Sistema não encontrou nenhuma Entidade com os dados informados|

## Tabela de Decisão
| **Cenário**            | **1**                             | **2**                                                   |
|------------------------|-----------------------------------|--------------------------------------------------------|
| **Dados da Entidade**    | Válidos                          | Inválidos    |
| **Pós-condição**        | Retorna lista de entidades | Informa que nenhuma entidade foi encontrada           |

# Caso de Uso E10 – Atualizar Entidade

## Tabela de Cenários
| **Cenários** | **Fluxos**            | **Fluxo Alternativo**             |
|--------------|-----------------------|------------------------------------|
| **Cenário 1** | Fluxo principal       | -                                  |
| **Cenário 2** | Fluxo principal       | 3.a - O Secretário não sabe o número de registro da Entidade |
| **Cenário 3** | Fluxo principal       | 6.a - Dados inválidos foram fornecidos |
| **Cenário 4** | Fluxo principal       | 6.b - Dados obrigatórios não foram fornecidos|

## Tabela de Decisão
| **Cenário**              | **1**                              | **2**                                    | **3**                                   | **4**                                   |
|--------------------------|------------------------------------|------------------------------------------|----------------------------------------|----------------------------------------|
|**Nº de Registro da Entidade** | Indicado | Não indicado                             | Indicado | Indicado |
| **Dados da Entidade**     | Válidos                           | Válidos                                  | Inválidos                        | Incompletos      |
| **Pós-condição**          | Atualiza os dados da entidade    | Lista de entidades de acordo com a busca | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios|
