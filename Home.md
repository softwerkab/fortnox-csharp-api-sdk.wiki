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
In order to connect to the main API you will need a **client-secret** and an **access-token**. 

The **client-secret** is provided to you when you create an app in your Fortnox developer portal. In order to get the **access-token**, you first need to obtain **API-code** (authorization code) by enabling your app (integration) in your regular Fortnox tenant. The **API-code** can then be easily exchanged for the non-expiring **access-token**.

The exchange can be done easily by using `FortnoxAuthClient` class.

```csharp
var fortnoxAuthClient = new FortnoxAuthClient()
{
	//(Optional) Set custom http client or other settings
	HttpClient = new HttpClient()
	{
		Timeout = TimeSpan.FromSeconds(10)
	}
}

var accessToken = fortnoxAuthClient.Activate(apiCode, clientSecret);

```

Once the access-token is retrieved, the `FortnoxClient` is used as an entry point for all the requests. It serves as a factory for creating connectors to specific resource. The connectors can be accessed simply by a property.

```csharp
var fortnoxClient = new FortnoxClient()
{
	//Set credentials
	AccessToken = "",
	ClientSecret = "",
	//(Optional) Set custom http client or other settings
	HttpClient = new HttpClient()
	{
		Timeout = TimeSpan.FromSeconds(10)
	}
};
   
//Getting connector
var customerConnector = fortnoxClient.CustomerConnector;
```

#### Security

Fortnox requires TLS protocol version 1.2+

By default, SDK should use this protocol as well. If the connection can not be established, check the `ServicePointManager.SecurityProtocol`. It should contain the `Tls12` or a `SystemDefault` value.


# Exception handling

The connectors does not keep information about the error anymore. Instead, two custom exceptions are thrown.

- `FortnoxApiException` in case of server error response. Contains additional data about the response.
- `NoResponseException` in case of no response from the server. Contains inner exception due to which no response was obtained.

Therefore, a single try-catch is needed, optionally with multiple catch clauses for special handling of the exception types. No additionally check for connector's error is needed anymore.

```csharp
Customer customer;

try
{
    customer = customerConnector.Get("1234");
}
catch (Exception ex)
{
	// do something
	Console.WriteLine(ex.Message);
}
```

# Connector, entity and subset

The package is generally built upon **connectors**, **entities** and **subsets**, where connector provides methods to handle resources in form of entities and subsets.
**Search** data objects were added to aggregate filters and settings for Find methods.

# Crud

```csharp
// create a customer
var customer = new Customer()
{
	customer.CustomerNumber = "123",
	customer.Name = "Stefan Andersson",
};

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

Fortnox defines several parameters to filter and limit the list of retrieved entities for each resource endpoint. In SDK, they are aggregated to **Search** classes. Some parameters are common (e.g. Limit, Offset, Page, SortOrder), but unfortunately it is not 100% guaranteed to work for all of the endpoints due to server side inconsistency and limited documentation.

```csharp
var searchSettings = new CustomerSearch()
{
	//limit page size to 50
	Limit = 50,

	//select page
	Page = 1, //by default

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
	// please note that this is a subset and not a full customer entity
	// however you can always get the full entity using the connector's Get method if needed
	Console.WriteLine(item.CustomerNumber);
}

```

The result of Find method is usually collection with metadata.
The metadata provides information about the current and total pages.