###Overview
Items listed here should help users solve basic *MythTV* configuration
problems. In no way, is this intended to replace their
[Wiki](http://www.mythtv.org/wiki/Main_Page). The search box on that
page is quite helpful.

###1st things 1st
What version of *MythTV* is running? The answer can be found by typing:
`mythbackend --version` on the backend. The relevant line looks like this:
<pre>
MythTV Version : v0.27-pre-85-g6122c1b
</pre>
and the version **must** be `v0.25` or higher.

###What are the requirements for *Mythtv for Android* and *Zeroconf*?
*Mythtv for Andriod* tries to locate all *MythTV* backend and frontend machines.
In order for the application to automatically discover these services, make sure
that the `avahi-daemon` is running.
Type: `ps ax | grep avahi | grep -v grep` to check.

Backend machines can be added manually, but,
at this time, there is no preferences editor for frontends. In order to use
the *MythMote* functionality, follow the distribution's instructions on installing
and enabling the *avahi-daemon*.

Additionally, *MythTV* must be compiled with `libdns-sd` enabled. To verify that it is, type:
`mythfrontend --version`. The string: `using_libdns_sd` must appear in the output. If it isn't
there, seek help via the distribution's form or recompile using the `--enable-sdl` option if
building from source.

Once installed and running, the app will be able to
auto-discover all frontends, and backends.

###*MythTV* logs report missing or inaccessible streaming files
Look for errors with text like the following:
<pre>
Error: Could not create builtinStorage Group directory '/home/mythtv/.mythtv/tmp/hls' for 'Streaming'
</pre>
If no streaming storage group is defined (which is OK,) then a path to a built-in
one will be developed. Or, if there's a need to store the streaming files
elsewhere (due to disk space restrictions,) then
use the `mythtv-setup` program on the Master Backend to configure (or repair)
a `Streaming` storage group with one or more directories. A typical
directory choice would be `/var/lib/mythtv/streaming`.

In either case, user `mythtv`, must have read-write permissions on the directory
chosen and be its owner and group.

###Recordings don't play
If a distribution or user built *MythTV*
and ran `configure` without the `--enable-libx264` switch, attempts to transcode and stream
video will fail. A clue would be text in the backend log file that looks like this:
<pre>
HLS(): Command '/usr/bin/mythtranscode --hls --hlsstreamid 48 --verbose general --loglevel info --syslog local7' returned 255
</pre>