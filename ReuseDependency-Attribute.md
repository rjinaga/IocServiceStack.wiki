if you want to use the same instance of dependency service that exists as dependency of another dependency, then you must mark the type as ReuseDependency.

#### Example

```c#
interface ILevel0
{
}
interface ILevel1
{
    string Value { get; set; }
}
interface ILevel2
{
    ILevel1 GetLevel1();
}


class Level0 : ILevel0
{
    [ReuseDependency(typeof(ILevel1))]
    public Level0(ILevel1 level1, ILevel2 level2)
    {
        if (!object.ReferenceEquals(level1, level2.GetLevel1()))
        {
            throw new InvalidServiceTypeException("ReferenceNotEqual");
        }
    }
}

class Level1 : ILevel1
{
    public Level1()
    {
        Value = Guid.NewGuid().ToString();
    }
    public string Value
    {
        get;

        set;
    }
}

class Level2 : ILevel2
{
    readonly ILevel1 _level1;
    public Level2(ILevel1 level1)
    {
        _level1 = level1;
    }
    public ILevel1 GetLevel1()
    {
        return _level1;
    }
}
```