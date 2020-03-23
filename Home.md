# Installation
We recommend and support installation as nuget package. For more information and help about nuget and installation please visit https://www.nuget.org/.

* Install nuget package Fortnox.NET.SDK in Visual Studio
* PM> Install-Package Fortnox.NET.SDK
<br>

:warning: 
Fortnox.NET.SDK NuGet is not currently updated due to some administration issues. Please download the last GitHub release and generate NuGet yourselves as a temporary solution.

# Prerequisites
SDK is implemented with **.NET Standard 2.0**
<br>
Minimal prerequisites are are **.NET Framework 4.6.1** or **.Net Core 2.0**
<br>
<br>
Check compatibility table for more details - https://docs.microsoft.com/en-us/dotnet/standard/net-standard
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
Fortnox requires TLS protocol version 1.2+ <br>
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
<br>

# Connector, entity and subset
The package is generally built upon connectors, entities and subsets. Where connector is your friend to handle resources in form of entities and subsets.
<br>
<br>

# Crud

```csharp
    using FortnoxAPILibrary; 
    using FortnoxAPILibrary.Connectors; 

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
<br>

# Search

```csharp
    using FortnoxAPILibrary; 
    using FortnoxAPILibrary.Connectors; 

    var customerConnector = new CustomerConnector();
    customerConnector.ClientSecret = "ABC";
    customerConnector.AccessToken = "DEF";
            
    // limit to 50
    customerConnector.Limit = 50;

    // sort
    customerConnector.SortBy = Sort.By.Customer.CustomerNumber;
    customerConnector.SortOrder = Sort.Order.Descending;

    // do only incorporate modified in last week
    customerConnector.LastModified = DateTime.Now.AddDays(-7);

    // narrow by name
    customerConnector.Name = "Stefan";

    // get a list of customers with meta-data
    var customers = customerConnector.Find();

    foreach (var item in customers.Entities)
    {
        // please not that this is a subset and not a full customer entity
        // however you can always get the full entity from connector if needed
        Console.WriteLine(item.CustomerNumber);
    }
```
<br>



