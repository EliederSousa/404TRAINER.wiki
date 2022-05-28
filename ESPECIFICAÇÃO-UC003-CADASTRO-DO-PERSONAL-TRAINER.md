***
![loguinho2](https://user-images.githubusercontent.com/62557235/156682805-769bc45e-1dd8-4d04-9c26-c029267a78ed.png)

## AUTOR: ELIEDER DAMASCENO SOUSA


## CASO DE USO UC003 SOLICITAR CADASTRO - PERSONAL TRAINER

|     | Solicitar Cadastro |
| --- | --- |
| Atores | Principal: Personal Trainer |
| Sumário | Permitir o Personal solicitar o cadastro no sistema |
| Complexidade | Média |
| Pré-Condições | Formulário de solicitação de cadastro do personal exibido |
| Pós-Condições | Informações do personal são armazenadas, estado da aprovação de solicitação <br> registrado e os dados são enviados para a aprovação do gerente|
| Pontos de Inclusão | Avaliação da documentação junto com a CONFEF |
| Pontos de Extensão | Não há |
***

## FLUXO PRINCIPAL

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Personal insere seu usuário, senha, confirma a senha e clica em <br> 'próximo' para as próximas informações de cadastro necessárias | 2. Sistema Busca por usuário nos cadastros anteriores <br> 3. Sistema armazena usuário e senha e exibe outra tela ao personal <br> com mais informações referente ao endereço |
| 3. Personal insere as informações referente ao seu endereço  | 4. Sistema armazena e valida os dados <br> 5. Sistema exibe a informação de que os dados do CREF do personal <br> será necessário para o cadastro |
| 5. Personal visualiza o aviso do uso do CREF e sinaliza que ENTENDEU <br> para prosseguir e inserir seus dados em outra tela  | 6. Sistema exibe a tela para o personal inserir seus dados referentes ao <br> CREF e aceitar os termos de uso do sistema |
| 6. Personal insere seus dados do CREF e concorda com os termos de uso <br> do sistema | 7. Sistema armazena os dados <br> 8. Sistema atualiza a situação do personal para "Aguardando Aprovação" <br> 9. Sistema informa ao personal que seus dados serão analisados e em <br> breve ele terá uma resposta |
***


## FLUXO ALTERNATIVO - CLIENTE NÃO ACEITA RECOMENDAÇÃO
| Ações do Ator | Ações do Sistema |
| --- | --- |
|  | 5. Sistema não aprova a documentação |
| 6. Cliente é notificado da rejeição do cadastro | |
***

 