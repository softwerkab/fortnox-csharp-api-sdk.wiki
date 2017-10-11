# Installation
We recommend and support installation as nuget package. For more information and help about nuget and installation please visit https://www.nuget.org/.

* Install nuget package Fortnox.NET.SDK in Visual Studio
* PM> Install-Package Fortnox.NET.SDK
<br>

# Prerequisites
.NET v4.5
<br>

# Connection
In order to connect to the main API you will need a client secret and access token. This information is provided to you by Fortnox when you register as developer. When working in a web environment with multiple users we recommend you to use either the second or third connection method.

```csharp
   // static variable
   ConnectionCredentials.ClientSecret = "";
   ConnectionCredentials.AccessToken = ""; 
 
   // instance variable
   connector.ClientSecret = "";
   connector.AccessToken = "";

   // combination
   ConnectionCredentials.ClientSecret = "";
   connector.AccessToken = "";
```
<br>




