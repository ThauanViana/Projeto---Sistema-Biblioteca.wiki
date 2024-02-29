|  | **CSU003 - Renovar** |
| -------- | ------- |
| Atores | Aluno |
| Sumário | Renovar o empréstimo do livro. |
| Pré-condições | O aluno precisa ter um empréstimo ativo. |
| Pós-condições  | A data de entrega do empréstimo será postergada. |


---
## CSU003 - Fluxo Principal
* 1 - O aluno solicita a extensão do período de empréstimo.
* 2 - O sistema notifica ao aluno que seu empréstimo foi estendido.
* 3 - Fim do caso de uso.


---
## CSU003 - Fluxo de exceção
* 2.1 - O sistema informa ao aluno que seu empréstimo não foi estendido pois existem outras pessoas na fila do livro emprestado.
* * 2.1.1 - Fim do caso de uso.