# FluentCRM Processing stages

The processing of a FluentCRM call takes place in the following stages: 

1. Select the Entity to operate on
1. Specify a set of zero or more records of that entity type to operate on.
1. Specify the connection to CRM
1. Specify operations on attributes.
1. Start the previously specified operations executing.

## Select Entity

The type of entity to be operated on is specified by selecting a type derived from the FluentCRM class.

For example: 

```C#
  FluentAccount.
```

## Select records

Records can be selected in two ways: -

- By Id
- By attribute values

To select a record by Id, simply call the appropriate factory method with the ID.

```C#
  FluentAccount.Account( accountId).
```

To select a record by attribute, use an Account() factory method without an Id, then a Where() clause, and one of the available conditions.

```C#
  FluentAccount.Account().Where("name").Equals("Alpine Ski House")
```
This selects *all* records with the name "Alpine Ski House". This means that zero or more records may be selected.

## Specify CRM connection

There are two ways to specify the CRM connection 
- using a global value for the CRM connection
- specifying the connection for each call.

These two approaches can be combined on an adhoc basis, with per-call having priority over the global setting.

To set the global connection value, use the "StaticService" method to set the connection value for all calls to FluentCRM.

```C#
   IOrganizationService orgService = ....
   FluentCRM.FluentCRM.StaticService = orgService;
````

Once this has been done, any call to any subclass of FluentCRM will pick up this global connection value.

```C#
   IOrganizationService orgService = ....
   FluentCRM.FluentCRM.StaticService = orgService;
   FluentAccount.Account().Where("name")... // Uses global connection value
```

Alternatively, the connection value can be specified explicitly in the factory method.  
**The specific connection in the factory method always overrrides the global value.**

```C#
   IOrganizationService orgService = ....
   FluentAccount.Account(orgService).Where("name")... // Uses specified connection value
```

## Specify operations

When we have selected a set of zero or more entity records, we then need to decide what to do with them.

This can be framed in the context of the "CRUD" model in the following way: -
- **C**reate - entity records are created in the perious stage where this makes more sense.
- **R**ead - do this with the UseAttribute() and UseEntity() functions. They will deal with a lot of null- and type- checking for you, and also manage the issue of whether you have zero, one or any records to process.
- **U**pdate - use the WeakUpdate() function. This will ensure that the attribute data has actually changed before trying to update.  
    - Note also that Clear() can be used to erase an attribute value
- **D**elete - use the Delete() function to delete **all** of the currently selected set of entity records.

Note that all of these work on **sets** of zero or more entity records.  
(Although strictly speaking Create() does not work on a set of records)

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

### Reading data

There are two main ways of retrieving data - either just retrieving a single attribute, or retrieving an entity containing a specific set of attributes.

#### Reading a single attribute.

The UseAttribute() function can be used to access the attribute values of any entities that are read.

```C#
FluentContact.Contact(context.GetOrganizationService())
             .Where("firstname").Equals("John")
             .UseAttribute( (string t) => Debug.WriteLine( $"John has a telphone number: {t}", "telephone1")...
```
This will read all Contact records where the "firstname" attribute has the value of "John".  
For each of these records where "telephone1" is non-null, it will call the closure.  
Note that it is possible that an Entity record will be found, but not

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

### Updating data

The WeakUpdate() function can be used to update a specific attribute in the selected entity records.

There are two forms: -
- WeakUpdate( attributeLogicalName, new value)
- WeakUpdate( attributeLogicalName, closure function)

There are some points to note here: -
- WeakUpdate will cause the existing value of the attribute to read before attempting the update.
- If the value will be unchanged, no update to the attribute will be attempted. (This includes attempts to update null with null)
- Bear in mind that WeakUpdate does nothing till the Execute() method is called. 
- The effect of using a static value vs a closure needs to be understood.
  - A static value is captured from the enclosing context before the Execute() function is called.  
    The same value will be used to update every selected record.
  - On the other hand, a closure will be called each time a value is required by weak update.  
    If the set to be updated contains 20 records, the closure will be called 20 times.  
    The closure can refer to variables captured from the surrounding context. It can also refer to any variables set in earlier closures in the call chain.
- All closures are called once per record in the set in the order in which they are declared in the Fluent call chain.

Some Examples: -
```C#
FluentContact.Contact()
    .Where("accountidname").Equals("Acme Co")
    .And
    .Where("telephone1").IsNull
    .WeakUpdate("telephone1", "01234 56700" )
    .Execute();
```
This will update the business phone number of all contacts at "Acme Co" to a fixed value (unless they already have a business phone number set)

```C#
var telephone = String.Empty;
FluentContact.Contact()
    .Where("telephone1").IsNull
    .BeforeEachRecord((e) => telephone = string.Empty)
    .UseAttribute<string>((t) => telephone = t, "telephone2","telephone3", "mobilephone","address1_telephone1")
    .WeakUpdate("telephone1", (string n) => telephone )
    .Execute();
```
This will find all contacts where "telephone1" is null.  
It will then find the first non null attribute out of "telephone2","telephone3", "mobilephone","address1_telephone1" and use it to update the "telephone1" attribute.  
Note that if none of the telephone attributes are set, the UseAttribute() closure will not be called. This could lead to a situation where "telephone1" is set to a telephone number from the previous record processed.  
We avoid this with the BeforeEachRecord() call that resets the telephone string to an empty value.

Another approach is to use the "default value" overload of the UseAttribute() method.
```C#
var telephone = String.Empty;
FluentContact.Contact()
    .Where("telephone1").IsNull
    .UseAttribute<string>(String.Empty /* Default value */, (t) => telephone = t, "telephone2","telephone3", "mobilephone","address1_telephone1")
    .WeakUpdate("telephone1", (string n) => telephone )
    .Execute();
```
In this case if none of the four candidate attributes have a non-null value, the closure will be called with the default value instead.

Also consider the difference between these two update calls: 

```C#
var mobileNumber = string.Empty;
FluentContact.Contact(contact1.Id)
    .UseAttribute((string m) => mobileNumber = m, "mobilephone")
    .WeakUpdate("telephone1", mobileNumber)
    .Execute();

mobileNumber = string.Empty;
FluentContact.Contact(contact1.Id)
    .UseAttribute((string m) => mobileNumber = m, "mobilephone")
    .WeakUpdate("telephone1", (string s) =>  mobileNumber)
    .Execute();
```
The first call will always set "telephone1" to an empty string.  
Only the second call will actually update the telephoen1 attribute with the value of the mobilenumber.

### Deleting Records

## Execute()

Start the execution of the Microsoft SDK CRM operations.

All of these FluentCRM call chains have to end in a call to Execute().  
Forgetting this is one of the most common ways in which errors can be introducted into FluentCRM.  

Just remember that nothing will happen until Execute() is invoked.
The benefit of working in this way is that it does allow you to build up an arbitarily complex call chain to be invoked when you finally invoke Execute().

Calling Execute() more than once on the same FluentCRM object is not supported.

a static