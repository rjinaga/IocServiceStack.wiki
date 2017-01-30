You can build and configure service decorators globally or contract level. Decorators of the interface will be executed when the instance is being created. It provides the flexibility of modifying the object or inject concrete objects at runtime.

### Register decorators with the global IoC container - Example
> You can also register decorators with the isolated containers.

```c#
var configRef = IocServicelet.Configure(config =>
{
  /* ..... */
  config.Decorators.Add(new CustomInjectorDecorator());
}

```

```c#
/*use decorator*/
namespace BusinessContractLibrary
{
    using IocServiceStack;
    using Models;

    [Contract, CustomerDecorator]
    public interface ICustomer
    {
        string AdditionalData { get; set; }
        void AddCustomer(Customer customer);
    }
}
```
```c#
/*Implement decorator*/
namespace BusinessContractLibrary
{
    using IocServiceStack;

    public class CustomerDecoratorAttribute : DecoratorAttribute
    {
        public override void OnBeforeInvoke(ServiceCallContext context)
        {
            base.OnBeforeInvoke(context);
        }
        public override void OnAfterInvoke(ServiceCallContext context)
        {
            //Set Default Value
	    var customer = context.ServiceInstance as ICustomer;	
            if (customer != null)
            {
                customer.AdditionalData = "Gold Customer";
            }
        }
    }
}

```