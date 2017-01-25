
### Accessing Service by Name
```c#
var sale = GetService<AbastractSale>("name of the service");
//var sale = GetService<AbastractSale>("Direct");
//var sale = GetService<AbastractSale>("Online");
```

### Multiple services implementation example

#### Contract Class

```c#
namespace BusinessContractLibrary
{
    using IocServiceStack;

    [Contract]
    public abstract class AbastractSale
    {
        public abstract string ProcessOrder();
    }
}
```

#### OnlineSale Class Implementation of AbastractSale

```c#
namespace BusinessService
{
    using BusinessContractLibrary;
    using IocServiceStack;

    [Service(Name = "Online")]
    public class OnlineSale : AbastractSale
    {
        public override string ProcessOrder()
        {
            return "Online";
        }
    }
}
```

#### DirectSale Class Implementation of AbastractSale

```c#
namespace BusinessService
{
    using BusinessContractLibrary;
    using IocServiceStack;

    [Service(Name = "Direct")]
    public class DirectSale : AbastractSale
    {
        public override string ProcessOrder()
        {
            return "Direct";
        }
    }
}
```
