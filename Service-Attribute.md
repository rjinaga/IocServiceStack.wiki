Service and contact auto mapper of IocServiceStack framework looks for interfaces and base class of a service, if base types are decorated with Contact attribute then framework will map the service to their contract(s). Service attribute has handy property is called Contracts which is array of types that can be mapped to the service. This property is useful when a service is inherited from the third party interfaces.

```c#
[Service(Contracts = new[] { typeof(IThirdParty) } )]
public class ServiceA : IThirdParty
{

}

//Observe here:  contract attribute is not specified to this interface, but this is specified at service level.
public interface IThirdParty
{
}

```