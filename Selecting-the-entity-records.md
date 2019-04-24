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
