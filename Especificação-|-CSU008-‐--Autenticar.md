|  | **CSU008 - Autenticar** |
| -------- | ------- |
| Atores | Aluno |
| Sumário | O aluno realiza a autenticação no sistema da biblioteca. |
| Pré-condições | O aluno precisa estar cadastrado. |
| Pós-condições  | O aluno estará autenticado no sistema. |


---
## CSU008 - Fluxo Principal
* 1 - O aluno informa ao sistema suas informações cadastrada no sistema (usuário e senha).
* 2 - O sistema verifica as informações.
* 3 - O sistema notifica o aluno de que a autenticação foi realizada com sucesso.
* 4 - Fim do caso de uso.


---
## CSU008 - Fluxo Alternativo
* 3.1 - O sistema notifica o aluno que as informações estão incorretas.
* * 3.1.1 - Retorno ao passo 1.