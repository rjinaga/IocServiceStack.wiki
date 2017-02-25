### IoC Container and Services

```c#
//Creates new container object.
var container = IocServicelet.CreateContainer();

//Adds service to the container
container.GetRootContainer() .Add<IEmployee, Employee>()
                             .Add<ICustomer, CustomerService>();

//Gets service
var provider = container.ServiceProvider;
var employee = provider.GetService<IEmployee>();
var customer = provider.GetService<ICustomer>();
```
