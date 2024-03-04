|  | **CSU005 - Devolver** |
| -------- | ------- |
| Atores | Aluno, Bibliotecário |
| Sumário | O aluno realiza a devolução de um livro. |
| Pré-condições | O aluno precisa estar num empréstimo. |
| Pós-condições  | O aluno não estará mais no mesmo empréstimo e o livro voltará à biblioteca. |


---
## CSU005 - Fluxo Principal
* 1 - O bibliotecário requisita informações do empréstimo do aluno pelo sistema.
* 2 - O sistema retorna as informações requisitadas ao bibliotecário.
* 3 - O bibliotecário verifica as informações e finaliza a devolução do livro emprestado ao aluno.
* 4 - O sistema registra os livro emprestados como disponíveis.
* 5 - O aluno recebe um comprovante de devolução do sistema por email.
* 6 - Fim do caso de uso.


---
## CSU005 - Fluxo de exceção
* 3.1 - O bibliotecário verifica as informações mas não recebe o livro emprestado ao aluno.
* * 3.1.2 - Fim do caso de uso.