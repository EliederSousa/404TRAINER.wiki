Autor: José Eduardo Bernardino Jorge

![image](https://user-images.githubusercontent.com/16262291/159995551-1d733357-d94d-4be2-b350-1009095f9d26.png)


### Caso de Uso UC002 Solicitação de um Personal Trainer

|     | Solicitação de Personal |
| --- | --- |
| Atores | Principal: Cliente <br />Secundário: 404 Trainer<br />Secundário: Personal Trainer |
| Sumário | Permitir que o cliente solicite um personal trainer ao sistema<br /> e ambas as partes aceitem a relação |
| Complexidade | Alta |
| Pré-Condições | Cliente deve estar logado em sua conta |
| Pós-Condições | Cliente aceita o personal trainer escolhido ou rejeita |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |


***


### Fluxo Principal

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Cliente solicita um personal trainer | 2. Sistema é notificado da solicitação<br />3. Sistema avalia o perfil do cliente<br />4. Sistema busca pela recomendação de um personal trainer<br />5. Sistema mostra os personal trainers encontrados |
| 6. Cliente é notificado com a lista de personal trainers<br />7. Cliente aceita a opção do personal trainer<br />8. Cliente aguarda a confirmação do personal trainer<br />9. Personal trainer é notificado<br />10. Personal trainer aceita o cliente e inicia o relacionamento | |

***


### Fluxo Alternativo 1 - Cliente não aceita recomendação
| Ações do Sistema | Ações do Ator |
| --- | --- |
| 7. Cliente não aceita a recomendação | 8. Sistema busca pela recomendação de um personal trainer |

### Fluxo Alternativo 2 - Personal trainer não aceita cliente
| Ações do Sistema | Ações do Ator |
| --- | --- |
| 10. Personal trainer não aceita o cliente | 11. Sistema busca pela recomendação de um personal trainer |
 