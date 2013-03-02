1. *Android SDK* needs to be installed
1. Connect the phone/tablet via `USB`
1. Run `adb devices` to verify the device is recognized by `adb`
1. From the PC, run the following command to backup `org.mythtv` data:
 - `adb backup -f ~/mythtv-android-frontend.ab -noapk org.mythtv`
 - When the *Android* device prompts for a password, enter nothing
1. Extract the data from the backup file with:
 - `dd if=mythtv-android-frontend.ab bs=1 skip=24 | openssl zlib -d | tar -xvf -`
1. Examine the data with the following:
 - `sqlitebrowser apps/org.mythtv/db/mythtvdb`
