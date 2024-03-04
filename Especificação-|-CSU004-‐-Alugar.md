|  | **CSU004 - Alugar** |
| -------- | ------- |
| Atores | Aluno, Bibliotecário |
| Sumário | O aluno solicita o empréstimo de um livro. |
| Pré-condições | O aluno em questão precisa estar cadastrado no sistema. |
| Pós-condições  | O aluno estará num empréstimo. |


---
## CSU004 - Fluxo Principal
* 1 - O bibliotecário solicita ao sistema o empréstimo de um livro ao aluno.
* 2 - O sistema registra o empréstimo do livro ao aluno.
* 3 - O sistema notifica o bibliotecário que o empréstimo foi realizado com sucesso.
* 4 - O aluno recebe um comprovante de empréstimo do sistema por email.
* 5 - Fim do caso de uso.


---
## CSU004 - Fluxo de exceção
* 2.1 - Não há livros disponíveis.
* * 2.1.1 - O sistema notifica o bibliotecário que o empréstimo não pode ser realizado e o motivo para tal.
* * 2.1.2 - Fim do caso de uso.

* 2.2 - O aluno está com empréstimo atrasado.
* * 2.2.1 - O sistema notifica o bibliotecário que o empréstimo não pode ser realizado e o motivo para tal.
* * 2.2.2 - Fim do caso de uso.