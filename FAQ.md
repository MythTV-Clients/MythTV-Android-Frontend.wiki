###Is there a quick start guide?
Yes, this it it!

On the initial page, look in the upper right for the wrench icon.
Select it and the `Preferences` page will appear. In the middle of the right column,
look for: `Scan Network` and select it. If the *MythTV* backend(s) are [properly
configured](MythTV-Configuration-Suggestions), they will be automatically
discovered and configured. A page will come up for each backend detected to
allow changes.
Most likely, users can simply press `Save`.

Backend settings would look something like this:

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
`Away` was designed for those users that want to access a
backend remotely, e.g. while riding
the bus to work, or from a friends house.

###Why would someone have multiple profiles under `Home` or `Away`?
The choices are there to allow users to define different routes to a single
backend.
It's possible that a `Home` user may have more than one route
to their backend, but it's even more likely that an `Away`
user would have multiple routes.

*MythTV Android Frontend* is able to keep data from multiple backends
in its database.
The hostname (as known to *MythTV*) is used to choose which information
in the database will be used. Typically, that's the same as the output
of the `hostname` command. But if non-default entries have been made in
`mysql.txt` (0.25) or `config.xml` (0.26 and above) then that name is used.

###What's required to set up `Away` profiles for a remote location?
There's nothing stopping users from putting
[Private Network](http://en.wikipedia.org/wiki/Private_network)
addresses here, but the real intent is for access outside of the home.
Please see: [Access MythTV Master Backend via SSH](Access-MythTV-Master-Backend-via-SSH)

###Some icons don't do anything, what's up with that?
This project is under development and some features haven't been completed.
For a list of working features, see: [Feature Status](Feature-Status).

###What to do when Recordings are synced, and an error message prints
If a message says "Recorded Program...", but has "(Backend error(s) detected)" at the
end, it means that the backend has invalid timestamps in the
progstart and or progend columns in the recorded table. The following may
help locate such recordings:
<pre>
SELECT title,progstart,progend FROM recorded ORDER BY progstart DESC,progend DESC;
</pre>

###Explain the status of some entries on the *Issues* page.
Users are encouraged to submit bugs or questions on on the
[Issues pages](https://github.com/MythTV-Clients/MythTV-Android-Frontend/issues).
So isn't it rude to mark some entries `Invalid`?

If the Issue is the result of some action/problem beyond *MythTV Android Frontend*'s control then it's
closed out as `Invalid`. Also, if the user was asked to supply more data and didn't, the issue will
be closed in about a month. Don't take it personally, besides, they can always be reopened.

###Troubleshooting connection/results problems
Please see: [Connection Troubleshooting Guidelines](Connection-Troubleshooting-Guidelines)
