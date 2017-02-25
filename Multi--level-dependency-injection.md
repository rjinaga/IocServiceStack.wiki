### Multi-level dependency injection using Root and Shared Containers.

#### Example
```c#
var container = IocServicelet.CreateContainer();
container.GetRootContainer().Add<ICustomer, CustomerService>(); /*this depends on the ICustomerRepository*/

container.GetSharedContainer().Add<ICustomerRepository, CustomerRepository>() /*this depends on the IDbContext*/
                              .Add<IDbContext>(()=> new AdventureDbContext())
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
