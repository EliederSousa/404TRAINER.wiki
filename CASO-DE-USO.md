***
![loguinho2](https://user-images.githubusercontent.com/62557235/156682805-769bc45e-1dd8-4d04-9c26-c029267a78ed.png)

## DIAGRAMA DE CASOS DE USO
![image](https://user-images.githubusercontent.com/73514316/170850577-bf6649a9-c311-462e-8c56-452e2c9da29e.png)


***

## DICIONÁRIO DE DADOS
### CLIENTE
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
| Código de identificação do cliente | Int | Código que irá identificar o cliente. |
| Nome do cliente | Varchar | Nome do cliente atribuido a esse código de identificação.|
| Usuário | Varchar | Nome de usuário do cliente no sistema. |
| Senha | Varchar | Senha de autenticação do cliente no sistema. |
| Endereço | Varchar | Informações relativas ao endereço do cliente. |
| Foto | BLOB | Foto para ter a identificação visual do cliente.|
***

### PERSONAL TRAINER
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
| Código de identificação do personal trainer | Int | Código que irá identificar o Personal Trainer. |
| Nome do Personal | Varchar |Nome do personal atribuido a esse código de identificação.|
|CREF | Varchar |Documento para validar a autenticidade do profissional.|
| Usuário | Varchar | Nome de usuário do personal no sistema. |
| Senha | Varchar | Senha de autenticação do personal no sistema. |
| Endereço | Varchar | Informações relativas ao endereço do personal. |
|Foto| BLOB | Foto para cadastrar a imagem visual do Personal no sistema.|
***

### GERENTE
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
| Código de identificação do gerente | Int | Código que irá identificar o Gerente. Tem um código que <br> fornece uma permissão maior no sistema. |
| Nome do Gerente | Varchar |Nome do gerente atribuído a esse código de identificação.|
| Usuário | Varchar | Nome de usuário do gerente no sistema. |
| Senha | Varchar | Senha de autenticação do gerente no sistema. |
|Foto| BLOB | Foto para cadastrar a imagem visual do Gerente no sistema.|
***

### SOLICITAR PERSONAL
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
|Código de identificação do cliente | Int | Código que irá identificar o cliente que está fazendo a solicitação. |
|Nome do cliente | Varchar | Nome do cliente atribuído a esse código de identificação para a confirmação.|
|Código de identificação do Personal Trainer | Int | Código que irá identificar o Personal Trainer solicitado. |
|Nome do Personal | Varchar |Nome do personal atribuído a esse código de identificação.|
|CREF | Varchar |Número do documento de certificação do personal estará a mostra para o cliente de forma que haja uma maior segurança e confiança na marcação do treino.|
| Valor | Float | O valor que o personal cobra pelo treino será exibido na solicitação.|
***

### REALIZAR PAGAMENTO
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
|Código de identificação do cliente | Int | Código que irá identificar o cliente que efetuará o pagamento. |
| Nome do cliente | Varchar | Nome do cliente atribuído a esse código de identificação para a confirmação.|
| Valor Total | Float | Valor referente ao pagamento total que será feito pelo cliente.|
| Forma de pagamento | Int | Se o cliente irá pagar com a forma 1 (crédito) ou forma 2 (débito) .|
***


### TROCAR MENSAGEM
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
|Código de identificação do cliente | Int | Obtém o Código do cliente que enviará a mensagem.  |
|Nome do usuário| Varchar | Obtém o nome do cliente para poder validar com o código.|
|Código de identificação do Personal Trainer | Int | Obtém o Código do Personal que o cliente quer enviar a mensagem.  |
|Nome do Personal | Varchar |Obtém o nome do personal para poder confirmar com o código.|
|CREF | Int |CREF para a confirmação do personal que está na troca de mensagem.|
***

### SOLICITAR CADASTRO - PERSONAL
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
|Código de identificação do Personal Trainer | Int | Personal que fará uma solicitação de cadastro tem um códigoo de identificação. |
|Nome do Personal | Varchar |Obtém o nome do personal para associar ao código.|
| Número do CREF | Int |Número do Documento de certificação do personal (CREF) para futura validação|
|Documento CREF| Varchar |Documento para a comprovação do número do CREF fornecido pelo Personal (Varchar pois será um link que encaminhará ao documento).|
***

### ACEITAR SOLICITAÇÃO - PERSONAL
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
| Nome do cliente | Varchar | Nome do cliente que fez a solicitação para o personal visualizar.|
| Usuário do cliente | Varchar | Nome de usuário do cliente que fez a solicitação para o personal visualizar. |
|Nome do Personal | Varchar |Obtém o nome do personal que recebeu uma solicitação de treino de um cliente.|
| Número do CREF | Int |Número do Documento de certificação do personal (CREF) para garantia de segurança associando <br> ao nome. |
***


### VALIDAR PERSONAL
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
|Código de identificação do Personal Trainer | Int | Código atribuído ao personal no pré-cadastro. |
| Nome do Personal | Varchar | Nome do personal para associar ao código.|
| Número do CREF | Int | Número do Documento de certificação do personal (CREF) para validação. |
|Documento CREF| Varchar |Documento para a comprovação do número do CREF fornecido pelo Personal (Varchar pois será um link que encaminhará ao documento).|
| Código de identificação do gerente | Int | Código que irá identificar o Gerente que irá analisar a solicitação do personal. |
| Nome do Gerente | Varchar | Nome do gerente atribuído a esse código de identificação.|
| Usuário do Gerente | Varchar | Nome de usuário do gerente que analisará a solicitação do personal no sistema. |

***

### GERENCIAR PAGAMENTO
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
| Código de identificação do gerente | Int | Código que irá identificar o Gerente que irá gerenciar um pagamento. |
| Nome do Gerente | Varchar | Nome do gerente atribuído a esse código de identificação.|
| Usuário | Varchar | Nome de usuário do gerente que irá gerenciar um pagamento. |
|Código de identificação do cliente | Int | Obtém o Código do cliente que fará pagamento.  |
|Nome do cliente| Varchar |Obtém o nome do cliente para poder validar com o código dado.|
|Código de identificação do Personal | Int |Obtém o Código do Personal que vai obter o pagamento.|
|Nome do Personal| Varchar |Nome do personal atribuido a esse código de identificação dado.|
|Valor combinado| Float |Valor do treino que foi estabelecido pelo personal trainer.|
| Forma de pagamento | Int | Se o cliente irá pagar com a forma 1 (crédito) ou forma 2 (débito).|

***



