This article assumes that IAuthorizationTokenProvider was implemented. For more details see -> [Authenticating to Exchange Online](https://github.com/ivfranji/Microsoft.RestServices/wiki/AuthenticatingApp)

This article will show how to retrieve all folders from "Top Of Information Store" within mailbox.

First step is to instantiate ExchangeService object:

```csharp

ExchangeService exchangeService = new ExchangeService(new TestAuthenticationProvider(), "testmbx1@domain.com", RestEnvironment.OutlookBeta);

```

Once ExchangeService is instantiated, FindFolders method can be used to retrieve list of the folders:

```csharp

foreach (MailFolder folder in exchangeService.FindFolders(WellKnownFolderName.MsgFolderRoot, new FolderView(20)))
{
    Console.WriteLine(
        "DisplayName: {0}. \r\nTotalItemCount: {1}\r\n\r\n", 
        folder.DisplayName,
        folder.TotalItemCount);
}

// Output:
//
// DisplayName: Archive.
// TotalItemCount: 0
//
//
// DisplayName: Conversation History.
// TotalItemCount: 0
//
//
// DisplayName: Deleted Items.
// TotalItemCount: 326
//
//
// DisplayName: Drafts.
// TotalItemCount: 0
//
//
// DisplayName: Inbox.
// TotalItemCount: 478
//
//
// DisplayName: Junk Email.
// TotalItemCount: 0
//
//
// DisplayName: Outbox.
// TotalItemCount: 0
//
//
// DisplayName: Sent Items.
// TotalItemCount: 478
//
//
// DisplayName: TestFindItemFolder.
// TotalItemCount: 19
//
//
// DisplayName: TestFolderSync1.
// TotalItemCount: 0
//
//
// DisplayName: TestFolderSync2.
// TotalItemCount: 0

```

Using same ExchangeService object, new mailbox can be impersonated and call can be executed in the context of it:

```csharp

exchangeService.MailboxId = new MailboxId("testmbx2@domain.com");
foreach (MailFolder folder in exchangeService.FindFolders(WellKnownFolderName.MsgFolderRoot, new FolderView(20)))
{
    Console.WriteLine(
        "DisplayName: {0}. \r\nTotalItemCount: {1}\r\n\r\n", 
        folder.DisplayName,
        folder.TotalItemCount);
}

```