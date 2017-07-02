#### Note: This wiki page is for Discore 2.x!
***

Discore supports multiple methods of authenticating with the Discord API.

## Authenticators
Authenticators are implemented through the `IDiscordAuthenticator` interface. These authenticators are then passed to any new `DiscordWebSocketApplication` or `DiscordHttpApplication` instances.

### Bot User Token
If your application is using a bot user, its token can be used for authentication:
```csharp
string token = "bot user token goes here";
// Create authenticator using the bot user token method
DiscordBotUserToken authenticator = new DiscordBotUserToken(token);
```

### OAuth 2 Client Credentials
To be implemented!

### Username and Password
To be implemented!