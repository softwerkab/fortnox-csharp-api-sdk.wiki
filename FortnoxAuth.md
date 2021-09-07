#### StaticToken Auth

You first need to obtain **API-code** (authorization code) by enabling your app (integration) in the end-user Fortnox portal.
The **API-code** can then be easily exchanged for the non-expiring **access-token**. 

The exchange can be done easily by using `FortnoxAuthClient` class.

```csharp
var fortnoxAuthClient = new FortnoxAuthClient();
var authWorkflow = fortnoxAuthClient.StaticTokenAuthWorkflow;
var accessToken = authWorkflow.GetToken(authorizationCode, clientSecret);
```

Both API-code and AccessToken obtained this way has GUID format, e.g. `e9e0d701-ef0b-4f3d-b8a5-21294de94c57`.
*Important*: AccessToken is never expiring


#### Standard (OAuth2) Auth

This auth workflow is more complex, however, it is more secure and commonly used for all types of integrations on web.
Please read the basics about OAuth2 [here](https://aaronparecki.com/oauth-2-simplified/)

Since this workflow requires web app and browser interaction, it can not be fully supported through SDK.
However, the SDK provides helper methods to hide the protocol details.

To access these helper methods, simply create the `FortnoxAuthClient` class.

```csharp
var fortnoxAuthClient = new FortnoxAuthClient();
var authWorkflow = fortnoxAuthClient.StandardAuthWorkflow;
```

1) Build the activation URI. This will create the URI which the end-user should be redirect to in order to initialize the oauth workflow.

```csharp
var authUri = authWorkflow.BuildAuthUri(clientId, scopes, state, redirectUri);
```

2) Exchange authorization-code for access-token and refresh-token
```csharp
var tokenInfo = authWorkflow.GetToken(authorizationCode, clientId, clientSecret, redirectUri);
var accessToken = tokenInfo.AccessToken;
var refreshToken = tokenInfo.RefreshToken;
```

3) Exchange refresh-token for new access-token and refresh-token
```csharp
var tokenInfo = authWorkflow.RefreshToken(refreshToken, clientId, clientSecret);
var accessToken = tokenInfo.AccessToken;
var refreshToken = tokenInfo.RefreshToken;
```

The AccessToken retrieved this way has JWT format. It can be decoded to retrieve some meta-information, for instance its expiration date.

##### Remarks

You can inject your own `HttpClient` to `FortnoxAuthClient` through constructor or property. By doing this, you can handle the low-level connection settings or inject a connection mock.

```csharp
var customHttpClient = new HttpClient()
{
	Timeout = TimeSpan.FromSeconds(10)
    // Other http client configuration //
};

var fortnoxAuthClient = new FortnoxAuthClient(authorization, customHttpClient);
```