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
