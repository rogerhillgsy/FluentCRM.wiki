### Reading an Entity

The FluentCRM also allows an Entity to be loaded with specific attributes.
For example: 
```C#
FluentContact.Contact(contact1.Id, service)
    .UseEntity((EntityWrapper contact) =>
        {
            myStruct.name = string.Join(" ", contact["firstname"], contact["lastname"]);
        },
        "firstname", "lastname")
    .Execute();
```

Note how the closure is called (for each entity records in the set) with an EntityWrapper object that contains the actual entity (and contains variosu methods to simplify access)
