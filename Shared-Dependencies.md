IocServiceStack finds the dependencies of root service from the immediate dependency sub container, if it could not be found then system searches in the shared sub container. Shared container provides flexibility to add common dependencies across the services.

```c#
container.GetSharedContainer()
	 .Add<ICustomerRepository, CustomerRepository>() /*this depends on the IDbContext*/
         .Add<IDbContext>(()=> new AdventureDbContext());
```
