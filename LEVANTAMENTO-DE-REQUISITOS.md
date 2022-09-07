***
![loguinho2](https://user-images.githubusercontent.com/62557235/156682805-769bc45e-1dd8-4d04-9c26-c029267a78ed.png)

# LEVANTAMENTO DE REQUISITOS
> 01. VALIDAÇÃO DO PERSONAL TRAINER
> 02. VISUALIZAÇÃO DOS PERSONAL TRAINERS
> 03. RECOMENDAÇÃO DE PERSONAL
> 04. SOLICITAÇÃO DO PERSONAL TRAINER
> 05. CONTRATAR PERSONAL
> 06. REALIZAR PAGAMENTO
> 07. SOLICITAÇÃO DE ACEITAR OU NEGAR PARA O PERSONAL TRAINER
> 08. CANCELAMENTO DE SESSÕES
> 09. AVALIAÇÃO DO PERSONAL
> 10. AGENDAMENTO DE TREINOS RECORRENTES


### VALIDAÇÃO DO PERSONAL TRAINER
|   [RNF001]   | VALIDAÇÃO DO PERSONAL TRAINER |
| --- | --- |
| NÚMERO DO REQUISITO| 1 |
| DESCRIÇÃO | O sistema irá pegar o CREF inserido pelo personal e constar no sistema da CONFEF se o documento é valido ou não, assim retornará se o personal está liberado para usar o aplicativo. |
| CLASSIFICAÇÃO | Requisito não Funcional. |
| DEPENDÊNCIAS| Personal Trainers inserirem o CREF. |
| ESFORÇO (PARA DESENVOLVER) | Alto. |
| RELEVÂNCIA (PARA NEGÓCIO) | Alta. |
| RISCO (PARA O PROJETO) | Médio. |
***
### VISUALIZAÇÃO DOS PERSONAL TRAINERS
|   [RF002]   | VISUALIZAÇÃO DOS PERSONAL TRAINERS |
| --- | --- |
| NÚMERO DO REQUISITO| 2 |
| DESCRIÇÃO | O sistema deve ser capaz de listar todos os Personal Trainers conveniados. |
| CLASSIFICAÇÃO | Requisito Funcional. |
| DEPENDÊNCIAS| Personal Trainers se cadastrem no sistema [RF001]. |
| ESFORÇO (PARA DESENVOLVER) | Alto. |
| RELEVÂNCIA (PARA NEGÓCIO) | Alta. |
| RISCO (PARA O PROJETO) | Baixo. |
***
### RECOMENDAÇÃO DE PERSONAL
|   [RNF003]   | RECOMENDAÇÃO DE PERSONAL |
| --- | --- |
| NÚMERO DO REQUISITO| 3 |
| DESCRIÇÃO | O sistema deve selecionar os melhores Personal Trainers que aproxima-se da localização atual do usuário. |
| CLASSIFICAÇÃO | Requisito não Funcional. |
| DEPENDÊNCIAS| O usuário deve estar cadastrado e com a localização atual ligada [RF001]. |
| ESFORÇO (PARA DESENVOLVER) | Alto. |
| RELEVÂNCIA (PARA NEGÓCIO) | Alta. |
| RISCO (PARA O PROJETO) | Alto. |
***
### SOLICITAÇÃO DO PERSONAL TRAINER
|   [RF004]   | SOLICITAÇÃO DO PERSONAL TRAINER |
| --- | --- |
| NÚMERO DO REQUISITO| 4 |
| DESCRIÇÃO | O cliente (cadastrado) deverá selecionar um Personal para solicitar um treino. |
| CLASSIFICAÇÃO | Requisito Funcional. |
| DEPENDÊNCIAS| Personal Trainers se cadastrem no sistema e usuário visualizarem os personais [RF001]. |
| ESFORÇO (PARA DESENVOLVER) | Alto. |
| RELEVÂNCIA (PARA NEGÓCIO) | Alta. |
| RISCO (PARA O PROJETO) | Médio. |
***
### CONTRATAR PERSONAL
|   [RF005]   | CONTRATAR PERSONAL |
| --- | --- |
| NÚMERO DO REQUISITO| 5 |
| DESCRIÇÃO | Guiar o usuário para a parte de contrato após a escolha de um determinado Personal Trainer. |
| CLASSIFICAÇÃO | Requisito Funcional. |
| DEPENDÊNCIAS| O usuário selecionar um Personal Trainer para contratar [RF004]. |
| ESFORÇO (PARA DESENVOLVER) | Médio. |
| RELEVÂNCIA (PARA NEGÓCIO) | Alta. |
| RISCO (PARA O PROJETO) | Médio. |
***
### REALIZAR PAGAMENTO
|   [RF006]   | REALIZAR PAGAMENTO |
| --- | --- |
| NÚMERO DO REQUISITO| 6 |
| DESCRIÇÃO | O usuário faz o pagamento referente a um treino que foi marcado com um Personal Trainer escolhido. |
| CLASSIFICAÇÃO | Requisito Funcional. |
| DEPENDÊNCIAS| O personal deve estar cadastrado e validado e o usuário solicitar um personal, o usuário deve ter solicitado um Personal Trainer[RF001][RF004][RF005]. |
| ESFORÇO (PARA DESENVOLVER) | Alto. |
| RELEVÂNCIA (PARA NEGÓCIO) | Alta. |
| RISCO (PARA O PROJETO) | Alto. |
***
### SOLICITAÇÃO DE ACEITAR OU NEGAR PARA O PERSONAL TRAINER
|   [RF007]   | SOLICITAÇÃO DE ACEITAR OU NEGAR PARA O PERSONAL TRAINER |
| --- | --- |
| NÚMERO DO REQUISITO| 7 |
| DESCRIÇÃO | O sistema deve mostrar ao Personal Trainer duas opções, negar ou aceitar, valor e local da solicitação de contrato feita. |
| CLASSIFICAÇÃO | Requisito Funcional. |
| DEPENDÊNCIAS| O usuário deve ter feito uma solicitação para determinado Personal Trainer que irá receber a solicitação e ter feito o pagamento pré-solicitado [RF001][RF004][RF005][RF006]. |
| ESFORÇO (PARA DESENVOLVER) | Alto. |
| RELEVÂNCIA (PARA NEGÓCIO) | Alta. |
| RISCO (PARA O PROJETO) | Alto. |
***
### CANCELAMENTO DE SESSÕES
|   [RF008]   | CANCELAMENTO DE SESSÕES |
| --- | --- |
| NÚMERO DO REQUISITO| 8 |
| DESCRIÇÃO | O sistema deve ser capaz de cancelar treinos agendados por um cliente. |
| CLASSIFICAÇÃO | Requisito Funcional. |
| DEPENDÊNCIAS| Cliente ter feito uma solicitação de treino [RF004]. |
| ESFORÇO (PARA DESENVOLVER) | Baixo. |
| RELEVÂNCIA (PARA NEGÓCIO) | Alta. |
| RISCO (PARA O PROJETO) | Médio. |
***
### AVALIAÇÃO DO PERSONAL
|   [RF009]   | AVALIAÇÃO DO PERSONAL |
| --- | --- |
| NÚMERO DO REQUISITO| 9 |
| DESCRIÇÃO | O sistema deve possibilitar a avaliação de um Personal Trainer por parte do cliente. |
| CLASSIFICAÇÃO | Requisito Funcional. |
| DEPENDÊNCIAS| Um treino deve ter sido realizado e o pagamento concluído [RF001][RF004][RF005][RF006][RF007]. |
| ESFORÇO (PARA DESENVOLVER) | Baixo. |
| RELEVÂNCIA (PARA NEGÓCIO) | Alta. |
| RISCO (PARA O PROJETO) | Baixo. |
***
### AGENDAMENTO DE TREINOS RECORRENTES
|   [RF010]   | AGENDAMENTO DE TREINOS RECORRENTES |
| --- | --- |
| NÚMERO DO REQUISITO| 10 |
| DESCRIÇÃO | O sistema deve ser capaz de agendar treinos recorrentes (baseados em dias da semana - semanais, e mensais). |
| CLASSIFICAÇÃO | Requisito Funcional. |
| DEPENDÊNCIAS| Cliente deve ter escolhido o Personal [RF004]. |
| ESFORÇO (PARA DESENVOLVER) | Baixo. |
| RELEVÂNCIA (PARA NEGÓCIO) | Baixa. |
| RISCO (PARA O PROJETO) | Baixo. |
***
