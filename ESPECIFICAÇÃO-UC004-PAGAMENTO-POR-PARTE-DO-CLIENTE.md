***
![loguinho2](https://user-images.githubusercontent.com/62557235/156682805-769bc45e-1dd8-4d04-9c26-c029267a78ed.png)

## AUTOR: VALDIR LOPES JUNIOR


## CASO DE USO UC004 PAGAMENTO POR PARTE DO CLIENTE

|     | Pagamento |
| --- | --- |
| Ator | Principal: Cliente <br /> |
| Sumário | Permitir que o cliente realize o pagamento da solicitação |
| Complexidade | Média |
| Pré-Condições | O Cliente deve ter feito uma solicitação, selecionando um Personal e um local |
| Pós-Condições | Informações do pagamento são armazenadas e são enviadas para o gerente gerenciar |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |
***


## FLUXO PRINCIPAL

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. O cliente visualiza o valor total da solicitação e clica em 'PRÓXIMO' para as próximas informações de pagamento necessárias <br /> | 2. Sistema exibe outra tela referente ao pagamento | 
| 3. O cliente seleciona a forma de pagamento do cartão(crédito ou débito) | 4. Sistema armazena a forma de pagamento escolhida
| 5. O cliente insere as informações referentes ao seu cartão, aceita os termos de uso e clica em 'FINALIZAR' | 6. Sistema valida as informações do cartão <br> 7. Armazena as informações referentes ao pagamento <br> 8. Envia o cliente para a tela de AGUARDANDO RESPOSTA DA SOLICITAÇÃO. |
| 9. O cliente visualiza o aviso de aguardando resposta da solicitação feita.
***

## FLUXO ALTERNATIVO - PASSO 6 - INFORMAÇÕES DO CARTÃO INVÁLIDAS
| Ações do Ator | Ações do Sistema |
| --- | --- |
|  | 6. Sistema informa ao cliente que as informações fornecidas referente ao cartão são inválidas <br> 7. Sistema retorna ao passo 5 |
***
 