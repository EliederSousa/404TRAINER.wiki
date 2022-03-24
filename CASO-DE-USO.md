***
![loguinho2](https://user-images.githubusercontent.com/62557235/156682805-769bc45e-1dd8-4d04-9c26-c029267a78ed.png)

## DIAGRAMA DE CASOS DE USO
![ankmskljças](https://user-images.githubusercontent.com/62557235/159976608-40c82a4a-84c0-42d5-9d61-68a95de3402e.png)
<Br />
<Br />
<Br />
***

## DICIONÁRIO DE DADOS
### CLIENTE
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
| Código de identificação do cliente | Int | Código que irá identificar o cliente. |
| Nome do cliente | Varchar | Nome do cliente atribuido a esse código de identificação.|
|CPF | Int|CPF para comprovar a autenticidade a existência do cliente. |
|Foto| BLOB | Foto para ter a identificação visual do cliente.|
<Br />
***

### PERSONAL TRAINER
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
| Código de identificação do personal trainer | Int | Código que irá identificar o Personal Trainer. |
| Nome do Personal | Varchar |Nome do personal atribuido a esse código de identificação.|
|CREF | Varchar |Documento para validar a autenticidade do profissional.|
|CPF |Int |Documento para reforçar a validação do Personal no sistema.|
|Foto| BLOB | Foto para cadastrar a imagem visual do Personal no sistema.|
<Br />
***

### SOLICITA PERSONAL
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
|Código de identificação do cliente | Int | Código que irá identificar o cliente que está fazendo a solicitação. |
|Nome do cliente | Varchar | Nome do cliente atribuído a esse código de identificação para a confirmação.|
|Código de identificação do Personal Trainer | Int | Código que irá identificar o Personal Trainer solicitado. |
|Nome do Personal | Varchar |Nome do personal atribuído a esse código de identificação.|
<Br />
***

### MANDA MENSAGEM
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
|Código de identificação do cliente | Int | Obtém o Código do cliente que enviará a mensagem.  |
|Nome do cliente | Varchar | Obtém o nome do cliente para poder validar com o código.|
|Código de identificação do Personal Trainer | Int | Obtém o Código do Personal que o cliente quer enviar a mensagem.  |
|Nome do Personal | Varchar |Obtém o nome do personal para poder confirmar com o código.|
|CREF | Int |Número do documento de certificação do personal estará a mostra para o cliente de forma que haja uma maior segurança e confiança na marcação do treino.|
<Br />
***

### CADASTRA PERSONAL
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
|Código de identificação do Personal Trainer | Int | Atribui um código de identificação ao Personal Trainer. |
|Nome do Personal | Varchar |Obtém o nome do personal para associar ao código.|
| Número do CREF | Int |Número do Documento de certificação do personal (CREF)|
|Documento CREF| Varchar |Documento para a comprovação do número do CREF fornecido pelo Personal (Varchar pois será um link que encaminhará ao documento).|
<Br />
***

### GERENCIA PAGAMENTO
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
|Código de identificação do cliente | Int | Obtém o Código do cliente que fará pagamento.  |
|Nome do cliente| Varchar |Obtém o nome do cliente para poder validar com o código dado.|
|Código de identificação do Personal | Int |Obtém o Código do Personal que vai obter o pagamento.|
|Nome do Personal| Varchar |Nome do personal atribuido a esse código de identificação dado.|
|Valor combinado| Float |Valor do treino que foi estabelecido pelo personal trainer.|
<Br />
***

### RECOMENDA PERSONAL
|Dado | Tipo de Dado | Descrição |
| --- | --- | --- |
|Código de identificação do cliente | Int | Obtém o Código do cliente para extrair as suas preferências do perfil. |
|Nome do cliente| Varchar |Obtém o nome do cliente para poder validar com o código dado.|
|Código de identificação do Personal | Int |Obtém o Código do Personal que vai obter o pagamento.|
|Nome do Personal| Varchar |Nome do personal atribuido a esse código de identificação dado.|
|Número do CREF do Personal| Int |Número do Documento de certificação do personal (CREF) de forma que o cliente tenha confiança na recomendação.|
***

