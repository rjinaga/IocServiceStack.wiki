**Configure Dependencies**

```c#
var configRef = IocServiceProvider.Configure(config =>
{
    config.Services((service) =>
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