###Is there a quick start guide?
Yes, this it it!

On the initial page, look in the upper right for the wrench icon.
Select it and the `Preferences` page will appear. In the middle of the right column,
look for: `Scan Network` and select it. If the *MythTV* backend(s) are [properly
configured](MythTV-Configuration-Suggestions), they will be automatically
discovered and configured. A page will come up for each backend detected and
allow changes to what was discovered.
Most likely, users can simply press `Save`.

The output would look something like this:

    Mythbackend on <SomeHostName>
    http://192.168.1.123:6544/

If the backend doesn't autoconfigure, select: `Add New
Home Profile` and enter a profile name and the
correct IP address (the `http://` and trailing `:6544/` will be added
automatically or they can be entered manually if something needs changing.)

###What is the purpose of the `Home` and `Away` choices?
`Home` is intended for accessing a *MythTV* backend within an intranet.
That's most likely going to be a home
[Private Network](http://en.wikipedia.org/wiki/Private_network).
`Away` was designed for those users that want to access the same
backend remotely, e.g. while riding
the bus to work, or from a friends house.

###Why would someone have multiple profiles under `Home` or `Away`?
The choices are there to allow users to define different routes to a single
backend.
It's possible that a `Home` user may have more than one route
to their backend, but it's even more likely that an `Away`
user would have multiple routes.

Note that in the current design, the *MythTV Android Frontend*
must be used to access a single *MythTV* backend. It is
**not** designed to access different backend machines. The key thing to
remember is that only one *MythTV* database should be accessed. This rule
also applies to users with multiple backends on virtual machines or
chroot jails.

###What if there's a need to switch between two (or more) backends?
As just mentioned, this isn't supported. But, it can be done.

Using the *Android*'s tools,`Force stop` the application, `Clear data`,
`Clear cache`, find the files under:
`/Root/Android/data/org.mythtv/cache`
and delete all of them. Restart the application
and from the initial screen, select `Preferences` and `Selected Home Profile`.
Choose the 'other' backend's profile and exit the screen.
Select `Home` and data from the 'other' backend will be retrieved automatically.

###What's required to use `Away` profiles from a remote location?
There's nothing stopping users from putting
[Private Network](http://en.wikipedia.org/wiki/Private_network)
addresses here, but the real intent is for access outside of the home.
Please see: [Access MythTV Master Backend via SSH](Access-MythTV-Master-Backend-via-SSH)

###Some icons don't do anything, what's up with that?
This project is under development and some features haven't been completed.
For a list of working features, see: [Feature Status](Feature-Status).

###Explain the status of some entries on the *Issues* page.
Users are encouraged to submit bugs or questions on on the
[Issues pages](https://github.com/MythTV-Clients/MythTV-Android-Frontend/issues).
So isn't it rude to mark some entries `Invalid`?

If the Issue is the result of some action/problem beyond *MythTV Android Frontend*'s control then it's
closed out as `Invalid`. Also, if the user was asked to supply more data and didn't, the issue will
be closed in about a month. Don't take it personally, besides, they can always be reopened.

<!--###What if someone wants to contribute to this *Wiki*?
Go for it. Please try to keep the format consistent.
- Speak in the third person (you haven't seen any reference to I or you 'til now.)
- Proper names are enclosed in asterisks, so \*Name\* becomes *Name*
- Commands/Buttons etc. are always enclosed in grave accents, so \`Preferences\` becomes `Preferences`
-->

###Troubleshooting connection/results problems
Please see: [Connection Troubleshooting Guidelines](Connection-Troubleshooting-Guidelines)