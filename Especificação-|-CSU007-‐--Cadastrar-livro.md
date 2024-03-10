|  | **CSU007 - Cadastrar Livro** |
| -------- | ------- |
| Atores | Bibliotecário |
| Sumário | Bibliotecário cadastra um livro na biblioteca. |
| Pré-condições | Bibliotecário precisa ter um livro. |
| Pós-condições  | O livro será cadastrado na biblioteca. |


---
## CSU007 - Fluxo Principal
* 1 - O bibliotecário informa ao sistema as informações do livro a ser cadastrado.
* 2 - O sistema cadastra o livro.
* 3 - O sistema notifica o bibliotecário que o cadastro foi realizado com sucesso.
* 4 - Fim do caso de uso.

---
## CSU007 - Fluxo de exceção
* 2.1 - O livro já está cadastrado no sistema.
* * 2.1.1 - O sistema notifica ao bibliotecário de que o livro já está cadastrado.
* * 2.1.2 - Fim do caso de uso.