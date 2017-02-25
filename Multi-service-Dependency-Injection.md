### Create IoC container and add services to it.
####Example

```c#
var container = IocServicelet.CreateContainer( );
container.GetRootContainer().Add<ICustomerValidation, PlatinumCustomerValidation>("Platinum")
                            .Add<ICustomerValidation, GoldCustomerValidation>("Gold")
                            .Add<ICustomerValidation, SilverCustomerValidation>("Silver");

```

#### Accessing service 
```c#
ICustomerValidation validation = ServiceManager.GetService<ICustomerValidation>("name of your service"); //Platinum or Gold or Silver

```