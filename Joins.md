# Implementing Joins with FluentCRM

## What is a Join?

It's worth taking a moment to think about what we mean by a join in CRM.

A join is a connection between the records of two entities.  
A join can be characterized as 1:N, N:1 or N:N.
A join can be an *inner* or an *outer* join.
We can chain multiple joins together to involve three or more entities.

Lets look at a join in the context of some familiar entities: Account and Contact.

Contacts generally have a parent account (not always, but we'll deal with that later).
Accounts may have multiple contacts associated with them. They may also have a single primary contact.

We say that accounts have a 1:N relationship with the Contacts. For each account there may be one or more contact records.This means that if we join a single account to related contact records, we may get zero or more contact records back.

From the contact perspective, each contact may be reltated ot only a single account. 

## Fluent CRM approach to Joins

## Additional Join features