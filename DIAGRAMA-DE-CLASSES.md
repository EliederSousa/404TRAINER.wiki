***
![loguinho2](https://user-images.githubusercontent.com/62557235/156682805-769bc45e-1dd8-4d04-9c26-c029267a78ed.png)
## DIAGRAMA DE CLASSES DE DOMÍNIO
![Diagrama de classes](https://user-images.githubusercontent.com/16262291/170844000-ecc26aa8-975d-402e-8cf6-2e1c7153fa53.png)


## DICIONÁRIO DE DADOS

### CLASSE _PESSOA_
A Classe _Pessoa_ será a nossa Classe Pai que terá atributos que serão herdados pelas classes filhas Cliente, Gerente e Personal Trainer.
|Atributos| Descrição |
| --- | --- |
| Nome | Nome completo da pessoa  |
| Usuário | Usuário que a pessoa usará no sistema |
| Senha | Senha usada para a autenticação da pessoa no sistema |
| Foto | Foto para a identificação da pessoa no sistema |
| Telefone | Telefone de contato da pessoa |
***

### CLASSE ENDEREÇO
A Classe Endereço contém atributos relacionados à localização do Cliente e Personal.
|Atributos| Descrição |
| --- | --- |
| Rua | Nome da rua do usuário |
| CEP | CEP do usuário |
| Cidade | Cidade que o usuário mora |
| Estado | Estado que o usuário mora |
| País | País que o usuário mora |
***

### CLASSE CLIENTE
A Classe Cliente é classe filha de _Pessoa_, portanto, herda os seus atributos. 
***

### CLASSE PERSONAL
A Classe Personal é classe filha de _Pessoa_, portanto, herda os seus atributos. Além dos atributos herdados, também possui o atributo CREF.
|Atributos| Descrição |
| --- | --- |
| CREF | Documento que comprova a formação acadêmica do profissional e o possibilita atuar como educador físico  |
***

### CLASSE GERENTE
A Classe Gerente é classe filha de _Pessoa_, portanto, herda os seus atributos. Além dos atributos herdados, também possui o atributo Admin.
|Atributos| Descrição |
| --- | --- |
| Admin | Atributo que dá para o Gerente a permissão para administrar o sistema |
***

### CLASSE _SITUAÇÃO_
A Classe Situação é uma Classe Pai serve para validar o cadastro do Personal Trainer no sistema.
***

### CLASSE SUSPENSO
A Classe Suspenso é classe filha de _Situação_, portanto, herda os seus atributos. Ela é referente a quando o Personal Trainer
é SUSPENSO no processo de validação do CREF.
***

### CLASSE APROVADO
A Classe Aprovado é classe filha de _Situação_, portanto, herda os seus atributos. Ela é referente a quando o Personal Trainer
é APROVADO no processo de validação do CREF.
***

### CLASSE REPROVADO
A Classe Reprovado é classe filha de _Situação_, portanto, herda os seus atributos. Ela é referente a quando o Personal Trainer
é REPROVADO no processo de validação do CREF.
***

### CLASSE PAGAMENTO
A Classe Pagamento serve para armazenar a forma de pagamento e o valor total da solicitação.
|Atributos| Descrição |
| --- | --- |
| Valor | Armazena a quantia que o Cliente deverá pagar ao Personal Trainer pelo treino |
| Forma de Pagamento | A forma que o pagamento será feito |
***

### CLASSE SOLICITAÇÃO
A Classe Solicitação possui atributos referentes ao que foi negociado pelo Cliente e o Personal para combinar um treino.
|Atributos| Descrição |
| --- | --- |
| Valor | Armazena a quantia que o Cliente deverá pagar ao Personal Trainer pelo treino |
| Local | Armazena o Local que o Cliente escolheu para o treino |
***

### CLASSE CHAT
A Classe Chat serve para fazer a comunicação do Cliente e Personal a cada solicitação feita.
***