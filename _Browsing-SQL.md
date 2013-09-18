1. The *Android SDK* needs to be installed, see:
 - [Development Environment Setup](https://github.com/MythTV-Clients/MythTV-Android-Frontend/wiki/_Development-Environment-Setup)
1. Connect the phone/tablet via `USB`
1. Run `adb devices` to verify the device is recognized by *adb*
1. From the connected PC, run the following commands to backup only the *org.mythtv* data:
 - `cd /tmp` (any writable directory is OK, users choice)
 - `adb backup -f mythtv-android-frontend.ab -noapk org.mythtv`
 - When the *Android* device prompts, choose: `Backup my data`
 - Do not use a password
1. Extract the data from the backup file with:
 - `dd if=mythtv-android-frontend.ab bs=1 skip=24 | openssl zlib -d | tar -xvf -`
1. Examine the data with the following:
 - `sqlitebrowser apps/org.mythtv/db/mythtvdb`
