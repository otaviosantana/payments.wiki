Para testar a aplicação pode-se utilizar a tela que está disponível em [http://localhost:8080/](http://localhost:8080/).

A API de transações é [http://localhost:8080/api/clients/{clientId}/transactions](http://localhost:8080/api/clients/{clientId}/transactions) e ele possui os seguintes métodos:

* Request Method: `GET` - Request Path: `/` - retorna todos as transações daquele clientId
* Request Method: `GET` - Request Path: `/{transactionId}` - retorna a transação do id passado como parâmetro
* Request Method: `POST` - Request Path: `/` - cria uma nova transação para o clientId informado.
JSON do Request
`{
	"buyer": {
		"name": "Teste Moip",
		"email": "teste@teste.com.br",
		"cpf": "28117940850"
	},
	"payment": {
		"amount": 1234.23,
		"type": "BOLETO"
	}
}`
