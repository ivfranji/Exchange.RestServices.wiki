Main entry point for consuming this library is ExchangeService. 

Simplest form of instantiating ExchangeService session is by providing BearerToken and EmailAddress of the mailbox:

```csharp

ExchangeService exchangeService = new ExchangeService("<bearer token>", "test@test.com");

```

Structure of the instantiated service looks like this:

```csharp

UserAgent                  : ExchangeRestClient
Url                        : https://outlook.office365.com/api/v2.0
TraceEnabled               : False
TraceFlags                 : None
TraceListener              : DefaultTraceListener
HttpResponseHeaders        :
ProxyServer                :
MailboxId                  : test@test.com
AuthorizationTokenProvider : SimpleAuthorizationTokenProvider
Preferences                : {}

```