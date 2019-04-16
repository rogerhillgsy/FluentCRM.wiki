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
The each of these records where "telephone1" is non-null, it will call the closure

### Updating data

### Creating new records

## Start the execution of the operations.