|  | **CSU001 - Cadastrar Aluno** |
| -------- | ------- |
| Atores | Aluno, Bibliotecário, Sistema da FEI |
| Sumário | Realizar o cadastro do aluno no sistema. |
| Pré-condições | O ser humano em questão precisa ser aluno da FEI. |
| Pós-condições  | O aluno está cadastrado no sistema. |


---
## CSU001 - Fluxo Principal
* 1 - O bibliotecário requisita ao sistema da FEI para obtenção de informações para cadastro do aluno.
* 2 - O sistema da FEI retorna as informações requeridas.
* 3 - O bibliotecário realiza o cadastro do aluno no sistema.
* 4 - O sistema envia um email para redefinição de senha ao email do aluno.
* 5 - Fim do caso de uso.


---
## CSU001 - Fluxo de exceção
* 3.1 - O aluno já está cadastrado no sistema.
* * 3.1.1 - O sistema notifica ao bibliotecário que o aluno já está cadastrado.
* * 3.1.2 - Fim do caso de uso.