##Work In Progress as of 11/20/2012

###Is there a quick start guide?
Yes, this it it!

On the initial page, look in the upper right for the wrench icon.
Select it and the `Preferences` page will appear. In the middle of the right column,
look for: `Scan Network` and select it. If the *MythTV* backend(s) are properly
configured, they will be automatically discovered and configured. A page will
come up for each backend detected and allow changes to what was discovered.
Most likely, users can simply press `Save`.

The output would look something like this:
<pre>
Mythbackend on yourHostName
http://192.168.1.123:6544/
</pre>
If the backend doesn't autoconfigure, select: `Add New
Home Profile` and enter a profile name and the
correct IP address (the `http://` and trailing `:6544/` will be added
automatically.)

###What is the purpose of the `Home` and `Away` choices?
`Home` is probably what most users want to use.
`Away` was designed for those users that want to access the same
*MythTV* backend outside of their home intranet, e.g. while riding
the bus to work, or from a friends home.

###Why would someone have multiple profiles under `Home` or `Away`?
The choices are there to allow users to define different paths to a single
backend.
Note that in the current design, the *MythTV Android Frontend*
must be used to access a single *MythTV* backend. It is
**not** designed to access different backend machines. The key thing to
remember is that only one `MythTV` database can be used. This exclusion
also applies to users running multiple backends on virtual machines and
chroot jails.

###What are the requirements for backend autodiscovery?
add `avahi` and `using_libdns_sd` comments

###What's required to setup `Away` profiles?
copy detail from the readme, cause i've never done it

###What if there's a need to switch between two (or more) backends?
explain how to delete the database and files

###Some icons don't do anything, what's up with that?
This project is under development and some features haven't been completed.
For a list of working features, see: [Feature Status](Feature-Status).

###Why are some [Issues](https://github.com/MythTV-Clients/MythTV-Android-Frontend/issues) marked `Invalid`
If the Issue is the result of some action/problem beyond MAF's control then it's
closed out as `Invalid`. Don't take it personally!
