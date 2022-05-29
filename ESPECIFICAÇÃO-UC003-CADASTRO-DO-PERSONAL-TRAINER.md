***
![loguinho2](https://user-images.githubusercontent.com/62557235/156682805-769bc45e-1dd8-4d04-9c26-c029267a78ed.png)

## AUTOR: ELIEDER DAMASCENO SOUSA


## CASO DE USO UC003 SOLICITAR CADASTRO - PERSONAL TRAINER

|     | Solicitar Cadastro |
| --- | --- |
| Atores | Principal: Personal Trainer |
| Sumário | Permitir o Personal solicitar o cadastro no sistema |
| Complexidade | Alta|
| Pré-Condições | Formulário de solicitação de cadastro do personal exibido |
| Pós-Condições | Informações do personal são armazenadas, estado da aprovação de solicitação <br> registrado e os dados são enviados para a aprovação do gerente|
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |
***

## FLUXO PRINCIPAL

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Personal insere uma foto, seu usuário, senha, confirma a senha e clica em 'próximo' para as próximas informações de cadastro necessárias | 2. Sistema Busca por usuário nos cadastros anteriores <br>3. Sistema armazena usuário e senha e exibe outra tela ao personal com mais informações referente ao endereço |
| 4. Personal insere as informações referente ao seu endereço e seu telefone para contato | 5. Sistema armazena e valida os dados <br> 6. Sistema exibe a informação de que os dados do CREF do personal será necessário para o cadastro |
| 7. Personal visualiza o aviso do uso do CREF e sinaliza que ENTENDEU <br> para prosseguir e inserir seus dados em outra tela  | 8. Sistema exibe a tela para o personal inserir seus dados referentes ao CREF e aceitar os termos de uso do sistema |
| 9. Personal insere seus dados do CREF e concorda com os termos de uso do sistema | 10. Sistema armazena os dados <br> 11. Sistema atualiza a situação do personal para "Aguardando Aprovação" <br> 12. Sistema informa ao personal que seus dados serão analisados e em breve ele terá uma resposta |
***


## FLUXO ALTERNATIVO - PASSO 2 - USUÁRIO JÁ CADASTRADO NO SISTEMA
| Ações do Ator | Ações do Sistema |
| --- | --- |
|  | 2. Sistema informa ao personal que já existe esse usuário no sistema e pede para inserir outro usuário <br> 3. Sistema continua no passo 1 |
***

## FLUXO ALTERNATIVO - PASSO 2 - SENHAS NÃO COINCIDEM
| Ações do Ator | Ações do Sistema |
| --- | --- |
|  | 2. Sistema informa ao personal que as senhas digitas não se coincidem <br> 3. Sistema continua no passo 1 |
***

## FLUXO ALTERNATIVO - PASSO 5 - DADOS INVÁLIDOS OU NÃO INFORMADOS
| Ações do Ator | Ações do Sistema |
| --- | --- |
|  | 5. Sistema informa ao personal que existem dados inconsistentes <br> 6. Sistema continua no passo 4 |
***

## FLUXO ALTERNATIVO - PASSO 10 - DADOS INVÁLIDOS OU NÃO INFORMADOS DO CREF
| Ações do Ator | Ações do Sistema |
| --- | --- |
|  | 10. Sistema informa ao personal que existem dados inconsistentes <br> 11. Sistema continua no passo 9 |
***

 