# Button to Keycode Translation

*Mythmote* (as packaged with *MythTV Android Frontend*) uses the *Services API* to send keycodes to the
frontend. For example:

    http://<frontendIP>:6547/Frontend/SendAction?Action=SELECT

Would return the following to a browser:

    <bool>true</bool>

The following list maps the icon to the keycode sent:

## 1st Screen
- TV+ (Channel up) -> CHANNELUP
- Bulb ->INFO
- Up Arrow -> UP
- TV Guide -> GUIDE
- Speaker))) (Volume Up) -> VOLUMEUP

***

- TV< (Channel Back) -> PREVCHAN
- Left Arrow -> LEFT
- Square -> SELECT
- Right Arrow -> RIGHT
- Speakerx (Mute) -> MUTE

***

- TV- (Channel Down) -> CHANNELDOWN
- Circled Arrow (Escape) -> ESCAPE
- Down Arrow -> DOWN
- Menu -> MENU
- Speaker) (Volume Down) -> VOLUMEDOWN

***

- Red Dot -> TOGGLERECORD
- Square -> STOPPLAYBACK
- Vertical Bars (Pause) -> PAUSE
- Play -> PLAYBACK

***

- |<< (Rewind to start) -> JUMPRWND
- << (Fast Rewind) -> RWNDSTKY
- >> (Fast Forward) -> FFWDSTKY
- >>| (Forward to end) -> JUMPFFWD

## 2nd Screen
- 0-9 -> 0-9
- Delete -> BACKSPACE
- Enter -> SELECT
