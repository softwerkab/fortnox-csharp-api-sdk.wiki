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
In order to connect to the main API you will need a client secret and access token. This information is provided to you by Fortnox when you register as developer. 

From version **v4.0.0** , `FortnoxClient` class was introduced to set default settings and credentials for connectors. It serves as a factory for creating connectors to specific resource.
This makes it possible to inject your own HttpClient.

```csharp
var fortnoxClient = new FortnoxClient()
{
	//Set credentials
	AccessToken = "",
	ClientSecret = "",
	//Set custom http client or other settings
	HttpClient = new HttpClient()
	{
		Timeout = TimeSpan.FromSeconds(10)
	}
};
   
//Getting connector
var customerConnector = fortnoxClient.Get<CustomerConnector>();
```

For backwards compatibility, the static credentials and direct connector creation are still allowed but not recommended.
Changes in static credentials are not applied to already created connectors.

```csharp
// static variable
ConnectionCredentials.ClientSecret = "abc";
ConnectionCredentials.AccessToken = "xyz"; 
var connector = new CustomerConnector();
 
// instance variable
var connector = new CustomerConnector();
connector.ClientSecret = "abc";
connector.AccessToken = "xyz";

// combination
ConnectionCredentials.ClientSecret = "abc";
var connector = new CustomerConnector();
connector.AccessToken = "xyz";
```

Fortnox requires TLS protocol version 1.2+

By default, SDK should use this protocol as well. If the connection can not be established, check the `ServicePointManager.SecurityProtocol`. It should contain the `Tls12` or a `SystemDefault` value.


# Exception handling

From version **v4.0.0**, the connector does not keep information about the error anymore. Instead, two custom exceptions are thrown.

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

In case of older version, the api errors were instead handled internally and propagated by connector's `Error` and `HasError` properties. Additional check like this was needed after every request.

```csharp
if (customerConnector.HasError)
{
	//Do something
	Console.WriteLine(customerConnector.Error.Message);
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

From version 4.0.0, the search object is required by Find() method argument instead of connector property. Among other reasons, this prevents bugs caused by reusing connector and forgetting about configured search filter.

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


In previous versions, search settings were defined on connector, either through Search property, or in older versions, directly through connector.

```csharp
// limit to 50
customerConnector.Search.Limit = 50;

//select page
customerConnector.Search.Page = 1; //by default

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
	// please note that this is a subset and not a full customer entity
	// however you can always get the full entity using the connector's Get method if needed
 	Console.WriteLine(item.CustomerNumber);
}
```