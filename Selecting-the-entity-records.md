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

Currently available selection criteria include: -
* Equals<T>(T value)
* NotEquals<T>(T value)
* IsNotNull
* IsNull
* In<T>(params T[] list)
* GreaterThan<T>(T value)
* LessThan<T>(T Value)
* BeginsWith( string prefix)
* Contains( string substring)
* DoesNotContain( string substring );

Finally, if not of these meets your requirements, you can roll-your-own conditions with the CRM SDK standard ConditionOperator values using:-

* Condition( ConditionOperator op)
or
* Condition<T>(ConditionOperator op, T value)
