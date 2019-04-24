### Creating new records

Instead of working with existing records, we also have the option to specify attributes and values to be used to create a new entity record.

```C#
FluentAccount.Account()
    .Create(new Dictionary<string, object>
    {
        {"name", name},
        {"telephone1", "123456789" },
        {"mobilephone", "445670234" },
    })
    .Execute();
```
This will create a new account record with the given attributes.
What if you want to know the ID of the new record?

```C#
var requestRef= Guid.Empty;
FluentAccount.Account(_orgService)
    .Create(new Dictionary<string, object>
    {
        {"name", name},
        {"telephone1", "123456789" },
        {"mobilephone", "445670234" },
    })
    .Id((id) => requestRef = id)
    .Create( new Dictionary<string, object>
    {
        {"address1_city", "New York"}
    })
    .Execute();
```
This also shows that you can add multiple Create() calls to the chain if your application requires that. This has the ultimate effect of creating an entity with all of the attributes in all of the Create() calls together.  
Note that only one single entity record is created, irrespective of how many times you call the Create() method.
Also note that nothing is created until Execute() is called.

The Create() function cannot be combined with other function such as UseAttribute(), UseEntity and WeakUpdate().
