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
