This framework supports multiple services. so if there are more services for the same interface added to the container by specifying service name, then you can map specific service by name to the particular parameter.

#### Example
```c#
var container = IocServicelet.CreateContainer(config=> { 
config.AddServices(s => s.AddDependencies(opt => { opt.Name = "Data"; })); });

//Add services to the root and dependency container
container.GetRootContainer().Add<IOrg, Organization>();

container.GetDependencyContainer("Data").Add<IExecutive, CEO>("CEO")
                                        .Add<IExecutive, CTO>("CTO");
```

```c#

interface IOrg
{
    IExecutive CEO { get; }
    IExecutive CTO { get; }
}
interface IExecutive
{
}

class Organization : IOrg
{
    public Organization([MapService("CEO")] IExecutive executive1, 
                    [MapService("CTO")] IExecutive executive2 )
    {
        CEO = executive1;
        CTO = executive2;
    }

    public IExecutive CEO
    {
        get; private set;
    }

    public IExecutive CTO
    {
        get; private set;
    }
}

class CEO : IExecutive
{

}
class CTO : IExecutive
{

}
```
