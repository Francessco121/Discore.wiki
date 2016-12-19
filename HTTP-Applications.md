If your Discord application does not require realtime interaction with the Discord API or does not have a bot user, Discore can be used as a simple interface with the Discord HTTP API.

To use Discore for just HTTP API usage, simply:
```csharp
// Create an HTTP application
DiscordHttpApplication app = new DiscordHttpApplication(authenticator);
// Get the Discord HTTP API interface for the Discord application specified above
DiscordHttpApi httpApi = app.HttpApi;
```

For creating the `authenticator`, see the [authentication documentation](./Authentication).

## HTTP API Interface
The `DiscordHttpApi` object provided from either a `DiscordHttpApplication` or a `DiscordWebSocketApplication` provides a simple interface with the Discord API that matches the way the HTTP API was broken down in [Discord's API documentation](https://discordapp.com/developers/docs/intro) (referring to the "resources" section).

For example, to get a user:
```csharp
DiscordHttpApi httpApi = app.HttpApi;
// User HTTP endpoints are specified under the "User" section in the Discord documentation
DiscordUser user = await httpApi.Users.Get(userId);
```

## Handling API Errors
If a request happens to trigger an API error, a `DiscordHttpApiException` will be thrown from end of the interface methods. This exception contains the Discord HTTP API error code, as well as the HTTP status code associated with the response.

Example usage:
```csharp
try
{
    DiscordUser user = await httpApi.Users.Get(userId);
}
catch (DiscordHttpApiException apiEx)
{
    if (apiEx.ErrorCode == DiscordHttpErrorCode.UnknownUser)
    {
        // The user we are looking for does not exist :(
    }
}
```