# FluentCRM Processing stages

The processing of a FluentCRM call takes place in the following stages: 

1. Select the Entity to operate on
1. Specify a set of zero or more records of that entity type to operate on.
1. Specify operations on attributes.
1. Start the previously specified operations executing.

## Select Entity

The type of entity to be operated on is specified by selecting a type derived from the FluentCRM class.

For example: 

```C#
  FluentAccount
```

## Select records

Records can be selected in two ways: -

- By Id
- By attribute values

To select a record by Id, simply call the appropriate factory method to cr

## Specify operations

## Start the execution of the operations.