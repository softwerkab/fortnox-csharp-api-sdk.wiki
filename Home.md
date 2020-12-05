# Installation
We recommend and support installation as NuGet package. For more information and help about NuGet and installation please visit https://www.nuget.org/.

* Install NuGet package Fortnox.NET.SDK in Visual Studio

* PM> Install-Package Fortnox.NET.SDK

  

NuGet Link - https://www.nuget.org/packages/Fortnox.NET.SDK/



# Prerequisites
SDK is implemented with **.NET Standard 2.0**

Minimal prerequisites are are **.NET Framework 4.6.1** or **.Net Core 2.0**

Check compatibility table for more details - https://docs.microsoft.com/en-us/dotnet/standard/net-standard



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
From version **v4.0.0** , `FortnoxClient` class was introduced to set default settings and credentials for connectors

```csharp
var fortnoxClient = new FortnoxClient()
{
	//Set credentials
    AccessToken = "",
    ClientSecret = "",
    //Set custom http client or other settings
    HttpClient = new HttpClient()
     {
         Timeout = Timespan.FromSeconds(10)
     }
}
   
//Getting connector
var connector = fortnoxClient.Get<CustomerConnector>();
```

Fortnox requires TLS protocol version 1.2+

By default, SDK should use this protocol as well. If the connection can not be established, check the `ServicePointManager.SecurityProtocol`. It should contain the `Tls12` or a `SystemDefault` value.


# Exception handling
In order to stabilize your application we always recommend you to use proper exception handling when integrating with our package. However, our following code examples **may or may not** always incorporate this kind of information.

```csharp
var articleConnector = new ArticleConnector();
Articles articles;

try
{
    articles = articleConnector.Find();
}
catch (Exception e)
{
	// do something
}

if (articleConnector.HasError)
{
	// do something else
	// generally a user friendly message in Swedish
 	Console.WriteLine(articleConnector.Error.Message);
}
```
From version **v4.0.0**, the connector does not keep information about the error anymore. Instead, two custom exceptions are thrown.

- `FortnoxApiException` in case of server error response. Contains additional data about the response.
- `NoResponseException` in case of no response from the server. Contains inner exception due to which no response was obtained.

Therefore, a single try-catch is needed, optionally with multiple catch clauses for special handling of the exception types. No additionally check for connector's error is needed anymore.

# Connector, entity and subset

The package is generally built upon **connectors**, **entities** and **subsets**, where connector is provides methods to handle resources in form of entities and subsets.



# Crud

```csharp
var customerConnector = new CustomerConnector();
customerConnector.ClientSecret = "ABC";
customerConnector.AccessToken = "DEF";

// create a customer
var customer = new Customer();
customer.CustomerNumber = "123";
customer.Name = "Stefan Andersson";
customerConnector.Create(customer);

// read a customer
customer = customerConnector.Get("123");

// update a customer
customer.Name = "Stefan Karlsson";
customerConnector.Update(customer);

// delete a customer
customerConnector.Delete("123");
```
# Search

```csharp
var customerConnector = new CustomerConnector();
customerConnector.ClientSecret = "ABC";
customerConnector.AccessToken = "DEF";
            
// limit to 50
customerConnector.Search.Limit = 50;

// sort
customerConnector.Search.SortBy = Sort.By.Customer.CustomerNumber;
customerConnector.Search.SortOrder = Sort.Order.Descending;

// do only incorporate modified in last week
customerConnector.Search.LastModified = DateTime.Now.AddDays(-7);

// narrow by name
customerConnector.Search.Name = "Stefan";

// get a list of customers with meta-data
var customers = customerConnector.Find();

foreach (var item in customers.Entities)
{
	// please not that this is a subset and not a full customer entity
	// however you can always get the full entity from connector if needed
 	Console.WriteLine(item.CustomerNumber);
}
```


From version 4.0.0, the search object is required by Find() method argument instead of connector property. Among other reasons, this prevents bugs caused by reusing connector and forgetting about configured search filter.

```csharp
var customerConnector = new CustomerConnector
{
	ClientSecret = "ABC", 
	AccessToken = "DEF"
};

var searchSettings = new CustomerSearch()
{
	//limit to 50
	Limit = 50,

	// sort
	SortBy = Sort.By.Customer.CustomerNumber,
	SortOrder = Sort.Order.Descending,

	// do only incorporate modified in last week
	LastModified = DateTime.Now.AddDays(-7),

	// narrow by name
	Name = "Stefan"
};

// get a list of customers with meta-data
var customers = customerConnector.Find(searchSettings);

foreach (var item in customers.Entities)
{
	// please not that this is a subset and not a full customer entity
	// however you can always get the full entity from connector if needed
	Console.WriteLine(item.CustomerNumber);
}
```