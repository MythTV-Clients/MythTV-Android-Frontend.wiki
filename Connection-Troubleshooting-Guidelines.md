###The "Cut It In Half" Introduction
The phone/tablet is all setup and yet messages or (lack of) results keep suggesting
that the *MythTV* backend can't be reached.  Or, the connection
is OK but videos can't be watched.

As with any device that connects to another over a network,
sometimes deciding where the problem is can become a guessing
game. The purpose of this Wiki is, at the very least, to cut
the problem in half and identify if the *Android* device is
sending messages to the *MythTV* backend or if the backend isn't
getting or responding to the messages.

###Connection Tests
Here are some tests, in increasing complexity that can help
diagnose the problem:

1. From a browser on the *Android* device go to `http://Backend:6544/stuff`
Expect to see the `MythTV Status` page. If it doesn't display, the backend might not
be running, or may be running on a version below 0.25.

1. Look at the *MythTV* backend log files.
*MythTV* doesn't log the messages used by this application by default, they
must be turned on. Type: `mythbackend --setverbose upnp` (the backend must
be running 1st.) To turn the messages off, type: `mythbackend --setverbose general`.

    Log files are stored in different places either by the choice of the user
or the distribution. If the location is unknown, type:
`ps ax | grep mythbackend | grep -v grep` on the backend. The result
will look similar to one this:
<pre>
mythbackend --logpath /var/log/mythtv --user mythtv
mythbackend --syslog local7 --user mythtv
</pre>
    If `--logpath` is used, then look in the directory following it for the most active file
named `mythbackend.<timestamp>.<pid>.log`.
If `--syslog` is used, then logs are written to `/var/log/syslog`, unless
`rsyslog` is configured, in which case the typical place for those logs is
back in `/var/log/mythtv` and the file name is `mythbackend.log`.

    Now that the log location is known, users can type: `tailf <location of the log file>`
Then, from the *Android* device, retry whatever was failing and
see what the logs are saying.

    Here are some samples of the output:

    Starting the application and pressing, Home, Upcoming will generate lines like this:
<pre>
2012-11-21 10:57:20.390763 I [3384/4916] HttpServer77 httprequest.cpp:1339 (ExtractMethodFromURL) - ExtractMethodFromURL(end) :  : /
2012-11-21 10:57:20.390886 I [3384/4916] HttpServer77 httprequest.cpp:230 (SendResponse) - HTTPRequest::SendResponse( File ) :200 OK -> 192.168.10.139:
2012-11-21 10:57:20.390895 I [3384/4916] HttpServer77 httprequest.cpp:339 (SendResponseFile) - SendResponseFile ( /usr/local/share/mythtv/html/index.html )
2012-11-21 10:57:20.390945 I [3384/4916] HttpServer77 httprequest.cpp:892 (TestMimeType) - HTTPRequest::TestMimeType(/usr/local/share/mythtv/html/index.html) - type is text/html
2012-11-21 10:57:20.391081 I [3384/4916] HttpServer77 httprequest.cpp:575 (SendFile) - SendResponseFile : --- size = 0, offset = 3040, sent = 3040
2012-11-21 10:57:20.553760 I [3384/4916] HttpServer77 httprequest.cpp:1339 (ExtractMethodFromURL) - ExtractMethodFromURL(end) :  : /
2012-11-21 10:57:20.553879 I [3384/4916] HttpServer77 httprequest.cpp:230 (SendResponse) - HTTPRequest::SendResponse( File ) :200 OK -> 192.168.10.139:
2012-11-21 10:57:20.553888 I [3384/4916] HttpServer77 httprequest.cpp:339 (SendResponseFile) - SendResponseFile ( /usr/local/share/mythtv/html/index.html )
2012-11-21 10:57:20.553935 I [3384/4916] HttpServer77 httprequest.cpp:892 (TestMimeType) - HTTPRequest::TestMimeType(/usr/local/share/mythtv/html/index.html) - type is text/html
2012-11-21 10:57:20.554065 I [3384/4916] HttpServer77 httprequest.cpp:575 (SendFile) - SendResponseFile : --- size = 0, offset = 3040, sent = 3040
2012-11-21 10:57:20.714886 I [3384/4916] HttpServer77 httprequest.cpp:1339 (ExtractMethodFromURL) - ExtractMethodFromURL(end) : GetVideoSourceList : /Channel
2012-11-21 10:57:20.714910 I [3384/4916] HttpServer77 servicehost.cpp:281 (ProcessRequest) - ServiceHost::ProcessRequest: GetVideoSourceList : GET /Channel/GetVideoSourceList HTTP/1.1
2012-11-21 10:57:20.715940 I [3384/4916] HttpServer77 httprequest.cpp:243 (SendResponse) - HTTPRequest::SendResponse(xml/html) () :200 OK -> 192.168.10.139: 4
2012-11-21 10:57:20.715962 I [3384/4916] HttpServer77 httprequest.cpp:264 (SendResponse) - HTTPRequest::SendResponse("40f7014ceca4ad9ec797b98097dc686d20594bd3") - Cached
</pre>

    From the Home screen, pressing Recording Rules will generate lines like this:
<pre>
2012-11-21 10:58:40.958152 I [3384/4916] HttpServer77 httprequest.cpp:1339 (ExtractMethodFromURL) - ExtractMethodFromURL(end) : GetRecordingArtwork : /Content
2012-11-21 10:58:40.958178 I [3384/4916] HttpServer77 servicehost.cpp:281 (ProcessRequest) - ServiceHost::ProcessRequest: GetRecordingArtwork : GET /Content/GetRecordingArtwork?Inetref=&Type=Banner HTTP/1.1
2012-11-21 10:58:40.958652 E [3384/4916] HttpServer77 services/content.cpp:125 (GetImageFile) - GetFile - FileName missing.
2012-11-21 10:58:40.958759 E [3384/4916] HttpServer77 servicehost.cpp:134 (Invoke) - MethodInfo::Invoke - An Exception Occurred: GetFile - FileName missing.
2012-11-21 10:58:40.958798 E [3384/4916] HttpServer77 servicehost.cpp:405 (ProcessRequest) - GetFile - FileName missing.
2012-11-21 10:58:40.958857 I [3384/4916] HttpServer77 httprequest.cpp:243 (SendResponse) - HTTPRequest::SendResponse(xml/html) () :500 Internal Server Error -> 192.168.10.139: 1
2012-11-21 10:58:41.495490 I [3384/4916] HttpServer77 httprequest.cpp:1339 (ExtractMethodFromURL) - ExtractMethodFromURL(end) : GetRecordingArtwork : /Content
2012-11-21 10:58:41.495515 I [3384/4916] HttpServer77 servicehost.cpp:281 (ProcessRequest) - ServiceHost::ProcessRequest: GetRecordingArtwork : GET /Content/GetRecordingArtwork?Inetref=&Type=Banner HTTP/1.1
2012-11-21 10:58:41.495988 E [3384/4916] HttpServer77 services/content.cpp:125 (GetImageFile) - GetFile - FileName missing.
2012-11-21 10:58:41.496052 E [3384/4916] HttpServer77 servicehost.cpp:134 (Invoke) - MethodInfo::Invoke - An Exception Occurred: GetFile - FileName missing.
2012-11-21 10:58:41.496090 E [3384/4916] HttpServer77 servicehost.cpp:405 (ProcessRequest) - GetFile - FileName missing.
2012-11-21 10:58:41.496152 I [3384/4916] HttpServer77 httprequest.cpp:243 (SendResponse) - HTTPRequest::SendResponse(xml/html) () :500 Internal Server Error -> 192.168.10.139: 1
2012-11-21 10:59:18.460048 I [3384/5003] ProcessRequest mainserver.cpp:1395 (HandleAnnounce) - MainServer::ANN Monitor
2012-11-21 10:59:18.460062 I [3384/5003] ProcessRequest mainserver.cpp:1397 (HandleAnnounce) - adding: mc0 as a client (events: 0)
2012-11-21 10:59:18.460612 I [3384/5003] ProcessRequest mainserver.cpp:1395 (HandleAnnounce) - MainServer::ANN Monitor
2012-11-21 10:59:18.460626 I [3384/5003] ProcessRequest mainserver.cpp:1397 (HandleAnnounce) - adding: mc0 as a client (events: 1)
2012-11-21 10:59:30.007275 I [3384/4916] HttpServer77 httprequest.cpp:1339 (ExtractMethodFromURL) - ExtractMethodFromURL(end) :  : /
2012-11-21 10:59:30.007410 I [3384/4916] HttpServer77 httprequest.cpp:230 (SendResponse) - HTTPRequest::SendResponse( File ) :200 OK -> 192.168.10.139:
2012-11-21 10:59:30.007423 I [3384/4916] HttpServer77 httprequest.cpp:339 (SendResponseFile) - SendResponseFile ( /usr/local/share/mythtv/html/index.html )
2012-11-21 10:59:30.007472 I [3384/4916] HttpServer77 httprequest.cpp:892 (TestMimeType) - HTTPRequest::TestMimeType(/usr/local/share/mythtv/html/index.html) - type is text/html
2012-11-21 10:59:30.007614 I [3384/4916] HttpServer77 httprequest.cpp:575 (SendFile) - SendResponseFile : --- size = 0, offset = 3040, sent = 3040
2012-11-21 10:59:30.435087 I [3384/4916] HttpServer77 httprequest.cpp:1339 (ExtractMethodFromURL) - ExtractMethodFromURL(end) : GetRecordedList : /Dvr
2012-11-21 10:59:30.435112 I [3384/4916] HttpServer77 servicehost.cpp:281 (ProcessRequest) - ServiceHost::ProcessRequest: GetRecordedList : GET /Dvr/GetRecordedList HTTP/1.1
2012-11-21 10:59:30.763380 I [3384/4916] HttpServer77 httprequest.cpp:243 (SendResponse) - HTTPRequest::SendResponse(xml/html) () :200 OK -> 192.168.10.139: 4
2012-11-21 10:59:36.177617 I [3384/4916] HttpServer77 httprequest.cpp:1339 (ExtractMethodFromURL) - ExtractMethodFromURL(end) : GetRecordingArtwork : /Content
2012-11-21 10:59:36.177642 I [3384/4916] HttpServer77 servicehost.cpp:281 (ProcessRequest) - ServiceHost::ProcessRequest: GetRecordingArtwork : GET /Content/GetRecordingArtwork?Inetref=&Type=Banner HTTP/1.1
2012-11-21 10:59:36.178146 E [3384/4916] HttpServer77 services/content.cpp:125 (GetImageFile) - GetFile - FileName missing.
2012-11-21 10:59:36.178221 E [3384/4916] HttpServer77 servicehost.cpp:134 (Invoke) - MethodInfo::Invoke - An Exception Occurred: GetFile - FileName missing.
2012-11-21 10:59:36.178259 E [3384/4916] HttpServer77 servicehost.cpp:405 (ProcessRequest) - GetFile - FileName missing.
2012-11-21 10:59:36.178315 I [3384/4916] HttpServer77 httprequest.cpp:243 (SendResponse) - HTTPRequest::SendResponse(xml/html) () :500 Internal Server Error -> 192.168.10.139: 1
2012-11-21 10:59:36.782438 I [3384/4916] HttpServer77 httprequest.cpp:1339 (ExtractMethodFromURL) - ExtractMethodFromURL(end) : GetRecordingArtwork : /Content
2012-11-21 10:59:36.782463 I [3384/4916] HttpServer77 servicehost.cpp:281 (ProcessRequest) - ServiceHost::ProcessRequest: GetRecordingArtwork : GET /Content/GetRecordingArtwork?Inetref=&Type=Banner HTTP/1.1
2012-11-21 10:59:36.782960 E [3384/4916] HttpServer77 services/content.cpp:125 (GetImageFile) - GetFile - FileName missing.
2012-11-21 10:59:36.783025 E [3384/4916] HttpServer77 servicehost.cpp:134 (Invoke) - MethodInfo::Invoke - An Exception Occurred: GetFile - FileName missing.
2012-11-21 10:59:36.783063 E [3384/4916] HttpServer77 servicehost.cpp:405 (ProcessRequest) - GetFile - FileName missing.
2012-11-21 10:59:36.783118 I [3384/4916] HttpServer77 httprequest.cpp:243 (SendResponse) - HTTPRequest::SendResponse(xml/html) () :500 Internal Server Error -> 192.168.10.139: 1
</pre>

    Home, Recordings results in lines like this:
<pre>
2012-11-01 16:42:17.081565 I [2758/5013] HttpServer97 httprequest.cpp:1339 (ExtractMethodFromURL) - ExtractMethodFromURL(end) : GetHostName : /Myth
2012-11-01 16:42:17.081589 I [2758/5013] HttpServer97 servicehost.cpp:281 (ProcessRequest) - ServiceHost::ProcessRequest: GetHostName : GET /Myth/GetHostName HTTP/1.1
2012-11-01 16:42:17.081700 I [2758/5013] HttpServer97 httprequest.cpp:243 (SendResponse) - HTTPRequest::SendResponse(xml/html) () :200 OK -> 192.168.10.139: 4
2012-11-01 16:42:17.487302 I [2758/5013] HttpServer97 httprequest.cpp:1339 (ExtractMethodFromURL) - ExtractMethodFromURL(end) : GetRecordScheduleList : /Dvr
2012-11-01 16:42:17.487327 I [2758/5013] HttpServer97 servicehost.cpp:281 (ProcessRequest) - ServiceHost::ProcessRequest: GetRecordScheduleList : GET /Dvr/GetRecordScheduleList HTTP/1.1
2012-11-01 16:42:17.608741 I [2758/5013] HttpServer97 httprequest.cpp:243 (SendResponse) - HTTPRequest::SendResponse(xml/html) () :200 OK -> 192.168.10.139: 4
</pre>

###Note that the next two suggestions are really debugging level tools.
They shouldn't be required by a user of this application. They're just here to
document their availability and get users started if that level of analysis
is required.

1. `tcpdump`

If nothing is seen in the backend logs, then the messages from
the *Android* device aren't getting to it. To see if messages are even
getting to the backend's host, type the following:
`tcpdump -c 500 -A 'host <tables/phone IP or hostname>'`
Expect to see some cryptic protocol fly by, but there should
also be some commands that can be recognized, such as:
<pre>
Server: Linux 3.2.0-32-generic, UPnP/1.0, MythTV 0.27.20120906-1
{"ProgramList": {"StartIndex": "0", "Count": "145", "TotalAvailable": "145",...
GetImageFile?StorageGroup=Fanart&FileName=\/CSI: NY Season 9_fanart.jpg",...
</pre>

1. *Wireshark*

This is a graphical interface with excellent displays and protocol analysis
features, however, if a user hasn't had any experience with it, it may present too
much of a learning curve to be of value.

The messages captured will, of course, be the same as with the previous steps,
but in a much easier to read format. Also, setting a filter to:
`ip.host == <tablet/phone hostname/ip address>` will remove any other traffic
on the users network. The output can be saved in a file and `pastebinit <filename>` can
be used to post it for others to look at.