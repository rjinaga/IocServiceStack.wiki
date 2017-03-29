The framework tries to find dependency in sub containers or shared container, if dependency does not exist, it throws an exception. Optional attribute at parameter level injects dependency if available in container(s) otherwise it sets default value (null) of that type.

#### Example

```c#

interface IEmployee
{
    IAddress Address { get; set; }
}

interface IAddress
{
}

class Employee : IEmployee
{
    public Employee([Optional]IAddress address)
    {
        Address = address;
    }

    public IAddress Address
    {
        get; set;
    }
}

```