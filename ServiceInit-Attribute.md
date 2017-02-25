When there are more constructors in a class, then you need to tell the framework which constructor to be invoked. By specifying the ServiceInit attribute, framework will invoke that particular constructor.

#### Example
```c#
[Service]
public class CustomerService2 : ICustomer
{
   ICustomerRepository _repository;

   public CustomerService2() /*Parameterless constructor*/
   {
   }        

   [ServiceInit] //Framework invokes this constructor.
   public CustomerService2(ICustomerRepository repository) /*parameterized constructor*/
   {
        _repository = repository;
   }
}
```
