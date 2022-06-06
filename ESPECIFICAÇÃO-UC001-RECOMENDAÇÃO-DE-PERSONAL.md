***
![loguinho2](https://user-images.githubusercontent.com/62557235/156682805-769bc45e-1dd8-4d04-9c26-c029267a78ed.png)

## AUTOR: MATHEUS HENRIQUE DA SILVA APOSTULO

## CASOS DE USO UC001 DE VISUALIZAR RECOMENDAÇÃO DE PERSONAL

|     | Recomendação de Personal |
| --- | --- |
| Atores | Principal: Cliente |
| Sumário | Permitir que o cliente seja recomendado com uma lista de personal trainers <br />com base em suas preferências |
| Complexidade | Fácil |
| Pré-Condições | Cliente deve estar logado em uma conta que tenha aceitado os Termos de uso do sistema  |
| Pós-Condições | Solicita o personal recomendado |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |


***


### FLUXO PRINCIPAL

| Ações do Ator| Ações do Sistema |
| --- | --- |
| 1. Cliente busca por recomendações de Personal Trainers | 2. Sistema mostra recomendação de Personal Trainer disponível
| 3. Cliente interage com a recomendação listada <br /> | 4. Sistema mostra informações da recomendação interagida | 
| 5. Cliente clica em 'CONTRATAR' o Personal que foi recomendado <br /> |  6. Sistema encaminha o cliente para a tela de solicitação |
***


### FLUXO ALTERNATIVO - Passo 5 - Usuário apenas favorita o Personal
| Ações do Ator | Ações do Sistema |
| --- | --- |
| 5. Cliente favorita o Personal Trainer que teve interesse | 6. Sistema armazena o Personal favoritado |
***

### FLUXO ALTERNATIVO - Passo 5 - Usuário pula recomendação
| Ações do Ator | Ações do Sistema |
| --- | --- |
| 5. Cliente pula o Personal recomendado | 6. Sistema continua no passo 1 |
***