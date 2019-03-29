# Extending CRM

One of the challenges of working with CRM is that there are a large number of different entitites, with different attributes, metadata and relationships found in the CRM system.

Add to this the fact that every site will usually define their own custom entities, which we also have to interact with.

Existing approaches are to use early bindings. These can be cumbersome to generate, and couple the code closely to a particular CRM organization.

Late bindings are less closely coupled to any particular CRM organization, but they have the downside that errors in specifying attributes may not be noticed until run-time or even until a partciular path through the code is taken.

The FluentCRM approach is closer to late binding, but one of the design objectives was to try to ensure that each attribute name was specified only once. Because this means that attribute names will be passed to (and verified by the CRM server) this avoids the problem of mis-named attributes in the code. If any attributes are mis-named they will be picked up on the first pass through the FluentCRM call when we try to read them from the CRM server.  
Note that this doesn't completely eliminate the problem, as there may be FluentCRM calls with mis-named attributes that are not on any execution path, but this approach does mitigate the problem.

## Extension Scenarios

There are two extensions scenarios that are considered here:

1. Adding support for a custom CRM entity
1. Adding support for relationships and joins.

### Adding custom CRM entity support

The FluentCRM approach to extending the model to support different entities is straightforward: all supported FluentCRM entities are direct or indirect subclasses of FluentCRM.

There are some requirements on what has to be in the sub-class, but a code snippet has been defined to simplify this process as described here: -  [[Extending FluentCRM]]

For non-standard scenarios the following extension points are available: -

[[FluentCRM entity subclass]]

### Adding support for relationships and joins.

FluentCRM provides supports for joining through relationships between entities.
The structure of these joins is defined in code in the FluentCRM classes.  
In many cases these joins require no further metadata, and will "just work". Usually this is where a join depends on the primary attribute.

For example the FluentAccount class can join to the FluentContact class.
The FluentAccount class will by default use the primary attribute "accountid" on its side of the join.  
The FluentContact class is slightly different, as it uses the "primarycustomerid" on its side of the join to the Account.
This is specified in the FluentContact class as shown here, to say that the join to account is through this attribute: -

```C#
private readonly Dictionary<string, string> _joinOn = new Dictionary<string, string>
{
    {"account", "parentcustomerid" },
};
```

All this works quite seamlessly in a join such as from an account to the contact records: 

```C#
FluentAccount.Account(account1.Id)
.Join<FluentContact>(
    c => c.UseAttribute<string>(s =>
        {
            // Do something with "lastname"
        }, "lastname"))
.Execute();
```
This returns all Contacts where account1 is the parent.  
Note that FluentCRM takes care of all the issues around Aliasing, etc.

### Supporting non-standard relationships

All this is fine, but what if we want to join from the account to the Primary contact of the account - the standard join just returns the set of contacts that have the account as parent.

The FluentCRM solution to this is to subclass FluentContact, and re-work the definition of the join so that we can write the following to join down to the primary contact: -

```C#
FluentAccount.Account(account1.Id)
    .Join<FluentPrimaryContact>(
        c => c.UseAttribute<string>(s =>
        {
            Debug.WriteLine(s);
        }, "lastname"))
    .Execute();
```
This returns the single contact that is the primary contact of the account (assuming that the primary contact has been defined).

The subclass FluentPrimaryContact simply redefines the Join and JoinFrom attributes as shown here: -

```C#
public override string JoinAttribute(string foreignEntityName)
{
    return "contactid";
}

public override string JoinFromAttribute(string foreignEntityName)
{
    if (foreignEntityName != "account")
    {
        throw  new NotImplementedException("Joining to primary contact - left entity must be an account");
    }
    return "primarycontactid";
}
```
This ensures that on the primary contact side the "contactid" is used as the join attribute.  
The overridden "JoinFromAttribute" method ensures that on the account side the "primarycontactid" is used on its side of the join.
