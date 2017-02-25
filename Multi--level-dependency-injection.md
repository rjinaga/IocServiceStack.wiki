### Multi-level dependency injection using root and dependency containers.
#### Example
```c#
var container = IocServicelet.CreateContainer(config =>
{
    config.AddServices(service =>
    {
        service.AddDependencies(opt =>
        {
            opt.Name = "D1";

            opt.AddDependencies(dopt =>
            {
                dopt.Name = "D2";
            });
        });
    });
});

container.GetRootContainer().Add<ICustomer, CustomerService>(); 

//Add dependency to D1
container.GetDependencyContainer("D1").Add<ICustomerRepository, CustomerRepository>();

//Add dependency to D2
container.GetDependencyContainer("D2").Add<IDbContext, AdventureDbContext>();

```
### OR Multi-level dependency injection using root and shared containers.
#### Example
```c#
var container = IocServicelet.CreateContainer( );
container.GetRootContainer().Add<ICustomer, CustomerService>();

container.GetSharedContainer().Add<ICustomerRepository, CustomerRepository>() 
                              .Add<IDbContext, AdventureDbContext>()
                              ;
```

```c#
public class CustomerService : ICustomer
{
    private ICustomerRepository _repository;
    public CustomerService(ICustomerRepository repository)
    {
        if (repository == null)
        {
            throw new ArgumentNullException(nameof(repository));
        }
        _repository = repository;
    }
}        

public class CustomerRepository : ICustomerRepository
{
    public CustomerRepository(IDbContext dbcontext)
    {
    }
}

public class AdventureDbContext : IDbContext
{

    public AdventureDbContext()
    {

    }
}
```
