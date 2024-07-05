This is the technical writing portfolio 

#  Samples Stripe API Documentation
## Introduction
 -> What is Stripe; What´s this API all abount; Use this API for financial management

## How to connedt to the Stripe API
..To connect to the Stripe API you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access...

## How to Authentiate to the Stripe API
Go to https://dashboard.stripe.com/test/apikeys (If you don´t have an account you have to create an account)
Obtain the API key.
Stripe API supports the following types of authentication:
-bearer token
      you can use: -H "Authorization: Bearer sk_test_51PZIED2LKTbXi0pVMIDcUu3wLm2NByQ9WEWbXvujK7Jm3JYNm9U1LE7kOj8FuDnsfrBckb5RJdCoINxWJs4CAV5K00TXhjqJ7j" instead of -u sk_test_51PZIED2LKTbXi0pVMIDcUu3wLm2NByQ9WEWbXvujK7Jm3JYNm9U1LE7kOj8FuDnsfrBckb5RJdCoINxWJs4CAV5K00TXhjqJ7j

## Requests and Responses of the Stripe API
What are the requests you can use..
What can you expect as a response..


## Functionality
What can you do using Stripe API?

As a developer you can:
-Check Balance on a credit card
- ...



### Balance
You can use the balance request to find out what´s the amount available on a credit card...

`GET` operation is only possible for this request
Endpoint
`**{{baseUrl}}/v1/balance**`
