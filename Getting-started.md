Main entry point for consuming this library is ExchangeService. 

Simplest form of instantiating ExchangeService session is by providing BearerToken and EmailAddress of the mailbox:

```csharp

ExchangeService exchangeService = new ExchangeService(
  "<bearer token>", 
  "test@test.com");

```