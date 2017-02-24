If dependency service is exist within the same container, then framework will not inject the dependency. In order to work you must set the Internal attribute to that specific parameter. By using External attribute, you can specify the dependency container name where dependency service must be retrieved. External attribute works towards their dependencies because internal data structure of containers follows the singly linked data structure, it does not look upward.

```c#
var container = IocServicelet.CreateContainer(config =>
{
    config.AddServices(service =>
    {
        service.AddDependencies(opt =>
        {
            opt.Name = "C1";

            opt.AddDependencies(dopt =>
            {
                dopt.Name = "C2";
            });
        });
    });
});

container.GetRootContainer().Add<ILevel0, Level0>()
                            .Add<ILevel2, Level2>();

container.GetDependencyContainer("C1").Add<ILevel1, Level1>();
container.GetDependencyContainer("C2").Add<ILevel3, Level3>();
```

```c#
class Level0 : ILevel0
{
    public Level0(ILevel1 level1, [Internal]ILevel2 level2, 
                  [External("C2")]ILevel3 levl3)
    {
      
    }
}
```

