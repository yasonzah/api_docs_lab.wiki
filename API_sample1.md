Welcome to the api_docs_lab wiki!

This is for tech writer's portfolio

# Sample Stripe API documentation
## Intro
 -> What is Stripe API? What's is all about? What's it is used for?
## How to connect to this API
... To connect to the Stripe API you need to use the https://api.stripe.com base URL.
You also need to register an account on Stripe.com to be able to get full access
## How to authenticate to Stripe API
.. go there .. do that .. obtain the API key
Supported types of authentication for Stripe API: 
- bearer token ... 
"Authorization: Bearer sk_test_51Mtv1BD4U0664dyVfRUDsf5DwChFKcRR5JuGVSXhDqX0AjXBlvQ9WMmLNS2kJjNHLEraAmAZvFraeYpZS9lwP8F7004cLM7shA" 

## Requests and Responses of the Stripe API

Requests you can use
What can you expect during response? 

## Functionality
What you can do with that API?

As a developer, using Stripe API can help with the following:
- Check the balance on the credit card
- ...
- 

### Balance

You can use the balance request to find out what the amount is available on the CC

`GET` operation is possible only for the following request. 
End-point is:  
`{{baseUrl}}/v1/balance`

Responses will return standard code

Response Code `200 OK`: 

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ]
}`






