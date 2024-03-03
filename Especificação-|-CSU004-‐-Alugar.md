|  | **CSU004 - Alugar** |
| -------- | ------- |
| Atores | Aluno, Bibliotecário |
| Sumário | O aluno solicita o empréstimo de um livro. |
| Pré-condições | O ser humano em questão precisa estar cadastrado no sistema. |
| Pós-condições  | O aluno estará num empréstimo. |


---
## CSU004 - Fluxo Principal
* 1 - O bibliotecário solicita ao sistema o empréstimo de um livro à um aluno.
* 2 - O sistema registra o empréstimo do livro ao aluno.
* 3 - O sistema notifica o bibliotecário que o empréstimo foi realizado com sucesso.
* 4 - O aluno recebe um comprovante de empréstimo do sistema por email.
* 5 - Fim do caso de uso.


---
## CSU001 - Fluxo de exceção
* 1.1 - O aluno já está cadastrado no sistema.
* * 1.1.1 - O sistema notifica ao aluno que o mesmo já está cadastrado.
* * 1.1.2 - Fim do caso de uso.