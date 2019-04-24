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
