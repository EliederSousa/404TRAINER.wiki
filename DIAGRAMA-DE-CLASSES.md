***
![loguinho2](https://user-images.githubusercontent.com/62557235/156682805-769bc45e-1dd8-4d04-9c26-c029267a78ed.png)
## DIAGRAMA DE CLASSES DE DOMÍNIO
![DIAGRAMA 22 05 ENTREGA](https://user-images.githubusercontent.com/73514316/169719934-60f45249-d966-47a0-9284-ff0d9e490140.png)


## DICIONÁRIO DE DADOS

### CLASSE _PESSOA_
A Classe _Pessoa_ será a nossa SuperClasse que terá atributos que serão herdados pelas classes filhas Cliente, Gerente e Personal Trainer.
|Atributos| Descrição |
| --- | --- |
| Nome | Nome completo da pessoa  |
| Usuário | Usuário que a pessoa usará no sistema |
| Senha | Senha usada para a autenticação da pessoa no sistema |
| Telefone | Telefone de contato da pessoa |
***

### CLASSE ENDEREÇO
A Classe Endereço contém atributos relacionados à localização do Cliente e Personal.
|Atributos| Descrição |
| --- | --- |
| CEP | Nome completo da pessoa  |
| Cidade | Usuário que a pessoa usará no sistema |
| Estado | Telefone de contato da pessoa |
| Rua | Telefone de contato da pessoa |
| País | Senha usada para a autenticação da pessoa no sistema |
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

### CLASSE VALIDAÇÃO
A Classe Validação serve para validar o cadastro do Personal Trainer no sistema.
|Atributos| Descrição |
| --- | --- |
| Confirmado | Atributo que identifica se o cadastro do Personal Trainer foi confirmado no sistema |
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

### CLASSE MENSAGEM
A Classe Mensagem serve para fazer a comunicação do Cliente e Personal a cada solicitação feita.
***