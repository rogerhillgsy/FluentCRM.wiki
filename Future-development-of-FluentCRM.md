# Future Plans

Future plans for the FluentCRM interface fall into two main groups.

- Enhancements and additions to the existing .Net interface.
- Implementation of FluentCRM in other languages or to use other APIs

## Enhancements to the existing interface

The existing .Net interface was written to solve the problems that I was facing at the time.  

No doubt other people who are trying to solve a different set of problems will be looking for a slightly different set of features from CRM.
I would encourage anyone who feels that FluentCRM needs additional functionality to get in touch with me with any (constructive) suggestions via github.

Areas that I think may need looking at include: -

- StrongUpdate - we currently have a WeakUpdate function that only updates CRM where absolutely necessary. Is there a market for a strong update? I've never felt the need, but YMMV.
- Optimization - FluentCRM currently carries out operations one message at a time. There is no attempt to use ExecuteMultipleRequest to batch calls to the CRM.
- Is there a need for a LINQ-like model for creating/updating linked entities in an atomic fashion? 

## Implementation of FluentCRM in other languages

There are two obvious targets for this that come to my mind.  

One is to target an implementation of FluentCRM at JavaScript. Although we do have an existing Xrm.Page interface (or it's V9 successor) there seems to me to be a market gap for a FluentCRM.js JavaScript library - maybe for use in JavaScript web resources?

The second is to re-engineer the .Net FluentCRM code to use the WebAPI.  
Actually this shouldn't be too hard, as most of the code in FluentCRM is not overly coupled to the Microsoft.CRM SDK.  
I would expect to seem some decent performance improvements from this.

And of course, a WebApi version of FluentCRM has a lot of synergy with FluentCRM.js - a JS implementation would almost certainly have to target the WebApi anyway.



