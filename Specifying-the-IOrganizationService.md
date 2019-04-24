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