1. *Android SDK* needs to be installed, see:
 - [Development Environment Setup](https://github.com/MythTV-Clients/MythTV-Android-Frontend/wiki/_Development-Environment-Setup)
1. Connect the phone/tablet via `USB`
1. Run `adb devices` to verify the device is recognized by *adb*
1. From the connected PC, run the following command to backup only the *org.mythtv* data:
 - `adb backup -f ~/mythtv-android-frontend.ab -noapk org.mythtv`
 - When the *Android* device prompts, choose: `Backup my data`
1. Extract the data from the backup file with:
 - `dd if=mythtv-android-frontend.ab bs=1 skip=24 | openssl zlib -d | tar -xvf -`
1. Examine the data with the following:
 - Install `sqlitebrowser` if required
 - `sqlitebrowser apps/org.mythtv/db/mythtvdb`
