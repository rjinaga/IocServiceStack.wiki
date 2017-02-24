When you don't need to inject a dependency in class constructor then you can specify the Ignore attribute in order to prevent dependency injection.

```c#
class CustomerService
{
   [Ignore("repository")]
   public CustomerService(ICustomerRepository repository)
   { 
     _repository = repository;
   }
}
```