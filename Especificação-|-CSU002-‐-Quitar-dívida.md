|  | **CSU002 - Quitar dívida** |
| -------- | ------- |
| Atores | Aluno; Adquirente |
| Sumário | Quitar a dívida do aluno. |
| Pré-condições | O aluno precisa ter um empréstimo atrasado. |
| Pós-condições  | Quitação da dívida. |


---
## CSU002 - Fluxo Principal
* 1 - O aluno solicita um método de pagamento da dívida.
* 2 - O sistema gera uma solicitação de quitação da dívida do aluno para o adquirente.
* 3 - O adquirente retorna o método de pagamento.
* 4 - O sistema repassa para o aluno a solicitação com o método de pagamento.
* 5 - O aluno realiza o pagamento da solicitação.
* 6 - O adquirente notifica o sistema de pagamento efetuado com sucesso.
* 7 - O sistema remove a dívida do aluno.

---
## CSU002 - Fluxo Alternativo
* 3.1 - O adquirente não retorna o método de pagamento.
* * 3.1.1 - O sistema notifica o aluno que não houve retorno do adquirente e mostra outras possíveis alternativas para quitação da dívida.
* * 3.1.2 - Retorna ao passo 1 do fluxo principal.

* 5.2 - O aluno requisita uma mudança do método de pagamento.
* * 5.2.1 - O sistema requisita o cancelamento da solicitação de pagamento ao adquirente.
* * 5.2.2 - Retorna ao passo 1.


---
## CSU002 - Fluxo de exceção
* 5.1 - O aluno realiza o pagamento da solicitação.
* * 5.1.1 - O aluno não realiza o pagamento da solicitação.
* * 5.1.2 - O sistema envia uma notificação ao aluno que não houve pagamento.