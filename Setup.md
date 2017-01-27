# Configure dependencies in your application startup

You can configure dependencies in several ways, either automatically wire up the services with their contracts or map the services with their contracts manually. You can also wire up the services together.

##Automatically wires up the services with three level dependencies

```c#
var configRef = IocServiceProvider.Configure(config =>
{
    config.AddServices((service) =>
    {
	/*if namespaces are not specfied, it finds for services in entire assembly.*/
        service.Namespaces = new[] { "BusinessService" };
        service.Assemblies = new[] { "BusinessServiceLibrary" };

        service.AddDependencies((repository) =>
        {
            repository.Name = "Repository";
            repository.Namespaces = new[] { "RepositoryService" }; ;
            repository.Assemblies = new[] { "RepositoryServiceLibrary" };

            repository.AddDependencies((data) =>
            {
                data.Name = "Data";
                data.Namespaces = new[] { "DataService" };
                data.Assemblies = new[] { "DataServiceLibrary" };
            });
        });

        opt.StrictMode = true;
    });
  //.RegisterServiceProvider(new ProxyServiceProvider());
});
```

***

##Manually wires up the services with two level dependencies

###Initialization

```c#
var configRef = IocServiceProvider.Configure(config =>
{
    config.Services((service) =>
    {
       service.AddDependencies((dopt) => {
            dopt.Name = "DataContext"; /*Dependency factory name */ 
       });
    });
});
```
### Add dependencies at level - 1 

```c#
configRef.GetServiceFactory()
         .Add<ICustomer, CustomerService>()
         .Add<IOrder, OrderService>();
```
### Add dependencies at level - 2 
```c#
configRef.GetDependencyFactory("DataContext") /* get dependency factory by name */
         .Add<IDbContext>(()=>new AdventureDbContext());
```
