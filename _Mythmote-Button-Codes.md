# Button to Keycode Translation

``Mythmote`` used the ``Services API`` to send keycodes to the
frontend. For example:

    http://<frontendIP>:6547/Frontend/SendAction?Action=SELECT

Would return the following to a browser:

    <bool>true</bool>

The following list maps the icon to the keycode sent:

## 1st Screen
- Channel up -> CHANNELUP
- Bulb ->INFO
- Up Arrow -> UP
- TV Guide -> GUIDE
- Volume Up -> VOLUMEUP

***

- Channel Back -> PREVCHAN
- Left Arrow -> LEFT
- Square -> SELECT
- Right Arrow -> RIGHT
- Mute -> MUTE

***

- Channel Down -> CHANNELDOWN
- Escape -> ESCAPE
- Down Arrow -> DOWN
- Menu -> MENU
- Volume Down -> VOLUMEDOWN

***

- Red Dot -> TOGGLERECORD
- Square -> STOPPLAYBACK
- Pause -> PAUSE
- Play -> PLAYBACK

***

- Rewind to start -> JUMPRWND
- Rewind -> RWNDSTKY
- Forward -> FFWDSTKY
- Forward to end -> JUMPFFWD

## 2nd Screen
- 0-1 -> 0-9
- Delete -> BACKSPACE
- Enter -> SELECT