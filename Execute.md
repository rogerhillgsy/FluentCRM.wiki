## Execute()

Start the execution of the Microsoft SDK CRM operations.

All of these FluentCRM call chains have to end in a call to Execute().  
Forgetting this is one of the most common ways in which errors can be introducted into FluentCRM.  

Just remember that nothing will happen until Execute() is invoked.
The benefit of working in this way is that it does allow you to build up an arbitarily complex call chain to be invoked when you finally invoke Execute().

Calling Execute() more than once on the same FluentCRM object is not supported.
