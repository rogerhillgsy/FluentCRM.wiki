# FluentCRM set operations.

We often find that we need to operate on a set of data - maybe delete a particular set or records, extract records into a DTO, or apply a modification to a set of records.

While this wasn't an original design objective of the FluentCRM interface - it's something that came out as a natural consequence of the way the library worked.

```C#
	var telno = string.Empty;

	FluentAccount.Account()
		.Where("name").Equals("Acme Co")                                                   // 1)
		.UseAttribute((string t) => telno = t, "telephone1", "telephone2","address1_telephone1")   // 2)
		.Execute();                                                                        // 3)

```

So what's happening here?

1) We're looking for accounts where the name of the account is "Acme Co"

2) We're going to try to find a phone number in one of the phone number fields.

3) Execute() starts the ball rolling.

This will extract a telephone number value into telno.

Now ask, what happens if there are two accounts with a name of "Acme Co"?

What actually happens is that the closure ``` (string t) => telno = t``` is called for every matching record.
So now you're thinking - how is this useful?
It isn't, (probably) but maybe we just need to rewrite it.

```C#
	var telnos = new List<string>();
	FluentAccount.Account()
		.Where("name").Equals("Acme Co")                                                   // 1)
		.UseAttribute((string t) => telnos.Add(t), "telephone1", "telephone2","address1_phone1")   // 2)
		.Execute();                                                                        // 3)
```

This looks a little more useful.

How about we try to make sure that we set up some accounts so that the "telephone1" field is set so that if it is empty we try to fill it from one of the other telephone fields.

```C#
	var telno = string.Empty;

	FluentAccount.Account(context.GetOrganizationService())
		.Where("name").Equals("Account1")
		.UseAttribute((string t) => telno = t, "telephone1", "telephone2","address1_phone1")
		.WeakUpdate<string>("telephone1", (s) => telno)
		.Execute();
```

Notice the use of the closure in the WeakUpdate() call. This updates the telephone1 attribute with the value returned by the closure (s) => telno.

We could write this differently: -

```C#
	var telno = string.Empty;

	FluentAccount.Account(context.GetOrganizationService())
		.Where("name").Equals("Account1")
		.UseAttribute((string t) => telno= t, "telephone1", "telephone2","address1_phone1")
		.WeakUpdate<string>("telephone1", telno)
		.Execute();
```

This compiles, but why wouldn't this work?
(Hint - "telephone1" ends up as an empty string, no matter what value any of the telephone fields have)

We can apply this to all accounts in our system if we wanted to: -

```C#
	FluentAccount.Account(context.GetOrganizationService())
		.Where("createdon").IsNotNull
		.UseAttribute((string t) => telno= t, "telephone1", "telephone2","mobilephone","phone1")
		.WeakUpdate<string>("telephone1",  telno)
		.Execute();
```

In Summary, a simple, but powerful approach to updating a set of records in CRM.