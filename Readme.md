Welcome to the PaymentService  API Specification

1. All API POST or GET request should be done via HTTPS request and not HTTP.

Https was used for ensuring a layer of security. Hsts() allows the browser to only exist over Https. Thus the browser force https request and not http request accepted.

2. API Descriptions

1. POST /v1/AddPaymentTransactions

This is to post a new payment transaction with unique transaction ID which merchant should provide.
Sample Post request:

{
	"TransactionId":"2",
	"CardNumber":"12345678910",
	"ExpiryDate":"11/2019",
	"Amount":2000,
	"Currency":"MUR",
	"CVV": 123
}

2. GET /v1/GetPaymentTransactions/

Return list of transactions.
Transactions are stored in a Dictionary where all transactions are saved as an Object for this exercise.

Special notes:

* The bank simulation was not done.
* The Card number and info was not blocked out.



