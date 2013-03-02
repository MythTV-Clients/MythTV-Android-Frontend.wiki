# What's this for?
For users that want to look at the log data created on an *Android*
device. These logs can also be forwarded/pasted for developer's use.

Here's how to get started.

## Download the *Android* Software Development Kit (SDK) Tools Only
1. Go to the [*Android SDK*](http://developer.android.com/sdk/index.html) page
1. Click on `Download` and select the proper `Tools Only` `Package` for the host's `Platform`
 - Note, skip over the *ADT Bundle* section
1. Agree to the `terms and conditions`
1. In this *Wiki* the download directory will be `~/source`
1. That these instructions were written using *\*buntu* platforms

## *ADT Tools Only* Configuration
1. `cd ~/source`
1. `unzip android-sdk_r<release>-<platform>.tgz`
1. 64 bit *Mythbuntu* users may need to install 32 bit libraries:
 - `sudo apt-get install ia32-libs`
1. Adjust the SDK user's $PATH variable, see: _Suggested `$PATH` Configuration_ below

## Using `monitor`
Not all of the steps listed below are required for any given
session, however, they are listed here for convenience.

1. Connect an *Android* device to a host *USB* port
1. Type `monitor`
1. In the lower window, look for the `LogCat` tab and click on it
1. To the far right of the same tab, click on the `maximize` icon
1. The default level is `verbose`, which is preferred
1. However, *ALL* messages will be logged, which isn't needed, so:
 - Click on the `+` on the left next to `Saved Filters`
 - Select a name for `Filter Name:`
 - In the `by Application Name:` box, type `org.mythtv`
 - Click on `OK`
1. If the tool's windows get completely lost, from the `Window` menu select `Reset Perspective...`

### Suggested `$PATH` Configuration (to be included in a `.bashrc` file for example)

    export ANDROID_HOME=~/source/android-sdk-<platform>/sdk
    
    type -P android > /dev/null
    if [ $? -ne 0 ]; then
       PATH=$ANDROID_HOME/tools:$PATH
    fi
    
    type -P adb > /dev/null
    if [ $? -ne 0 ]; then
       PATH=$ANDROID_HOME/platform-tools:$PATH
    fi

