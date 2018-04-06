Para testar a aplicação pode-se utilizar a tela que está disponível em [http://localhost:8080/](http://localhost:8080/).

A API de transações é [http://localhost:8080/api/clients/{clientId}/transactions](http://localhost:8080/api/clients/{clientId}/transactions) e ele possui os seguintes métodos:

* Request Method: `GET` - Request Path: `/` - retorna todos as transações daquele clientId
* Request Method: `GET` - Request Path: `/{transactionId}` - retorna a transação do id passado como parâmetro
* Request Method: `POST` - Request Path: `/` - cria uma nova transação para o clientId informado.
JSON do Request para `BOLETO` 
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
JSON do Request para `CREDIT_CARD` 
`{
	"buyer": {
		"name": "Teste Moip",
		"email": "teste@teste.com.br",
		"cpf": "28117940850"
	},
	"payment": {
		"amount": 23.32,
		"type": "CREDIT_CARD",
		"card": {
			"cardHolderName": "Teste Moip",
			"number": "XXXXXXXXXXXXXXXX",
			"cvv": xxx,
			"cardExpirationDate": "yyyy-MM-dd"
		}
	}
}`

O campo que identifica se o pagamento é via cartão ou boleto é o payment.type e ele deve ser preenchido com os valores `BOLETO` ou `CREDIT_CARD`. Para o campo de data de expiração do cartão deve-se utilizar o formato `yyyy-MM-dd`