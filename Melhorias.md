Algumas melhorias identificadas no desenvolvimento:
* Separar o frontend e backend em projetos/aplicações distintas para que o deploy de 1 não necessariamente interfira no deploy do outro. Além disso é mais fácil dimensionar a API/frontend conforme necessidade
* Utilização de autenticação no front/API com um access token contendo o clientId e removendo a opção de inserir o clientId nos formulários
* Utilizar o mockkid para respostas das APIs de criação de boleto e cartão
* Layout do frontend e mensagens de validação
* Implementar um healthcheck para verificar se as dependências estão up
* Utilizar o javascript da moip para criptografia dos dados do cartão
* Separar o build e o start da aplicação ao criar a imagem Docker
* Implementar testes de integração para garantir que os WebServices continuem funcionando corretamente
