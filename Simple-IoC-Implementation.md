### Simple IoC Implementation  Example

```c#
   var simpleContainer = IocServicelet.CreateIocContainer();
   
   //different overloads of add method 
   simpleContainer.GetServiceFactory().Add<IEmployee, Employee>()
                                .Add<IEmployee>(() => new Employee1(), "Employee1") 
                                .Add<IEmployee>(() => new Employee2(), "Employee2")
                                .Add<IEmployee>(typeof(Employee3), "Employee3")
                                .Add<IEmployee, SeniorEmployee>("Senior")
                                .Add<IExecutive>(typeof(Executive));
```

### Accessing Service

```c#
// returns new instance of Employee
  var employee  = ServiceManager.GetService<IEmployee>(); 
// returns new instance of Employee1
  var employee1 = ServiceManager.GetService<IEmployee>("Employee1"); 
// returns new instance of Employee2
  var employee2 = ServiceManager.GetService<IEmployee>("Employee2"); 
// returns new instance of Employee3
  var employee3 = ServiceManager.GetService<IEmployee>("Employee3"); 
// returns new instance of Senior
  var senior    = ServiceManager.GetService<IEmployee>("Senior"); 
// returns new instance of Executive
  var executive = ServiceManager.GetService<IExecutive>(); 

```