Main entry point for consuming this library is ExchangeService. 

Simplest form of instantiating ExchangeService session is by providing BearerToken and EmailAddress of the mailbox:

```csharp

ExchangeService exchangeService = new ExchangeService("<bearer token>", "test@test.com");

UserAgent                  : ExchangeRestClient
Url                        : https://graph.microsoft.com/beta
TraceEnabled               : False
TraceFlags                 : None
TraceListener              : DefaultTraceListener
HttpResponseHeaders        :
ProxyServer                :
MailboxId                  : ivfranji@microsoft.com
AuthorizationTokenProvider : SimpleAuthorizationTokenProvider
Preferences                : {}

```
