These instructions show you how to access your MythTV Master backend remotely over SSH without exposing it to the public internet.

## Prerequisites
1. SSH needs to be enabled on your MythTV Master Backend
  - This is most likely the case
2. Enable SSH access through your home router
3. (Optional) Setup a SSH Key Pair

## Setup
1. Enable SSH for your distribution
  - This is specific to your distribution, so If you aren't already using SSH, look up the relevant documentation for your distribution.  If you are using Mythbuntu or LinHES, this is already done for you.
2. Enable SSH access through your home router
  - This is also specific to your router. Just be sure to setup the appropriate port forwarding for SSH traffic.
3. (Optional) Setup a SSH Key Pair, this should be completed on your client, not the MythTV Master Backend
  - Open a terminal and enter 'ssh-keygen -t rsa -b 1024'
  - When prompted, enter a password if you like, or just press Enter through them
  - Type 'ssh-copy-id user@mythtv_master_backend', when prompted enter the password for your account on your MythTV Master Backend.
  - Now, when you SSH into your MythTV Master Backend, authentication will be handled via SSH Key Pairs

## Post Configuration

These instructions are specific to your client.  It is assumed you are using the default MythTV Master Backend port of 6544 and the default MythTV Frontend port 6547.  The second port is optional.

### Accessing MythTV Master Backend from any Linux computer outside of your home network

1. On your computer open a Terminal
2. Enter 'cd .ssh'
3. Edit the file 'config'
  - If it doesn't exist, create it
4. Add the following entries
Host your_master_backend  (where your_master_backend is your dynamic dns entry i.e. mythv.dyndns.org)
        LocalForward 6544 localhost:6544
        LocalForward 6547 localhost:6547 (optional)
5. SSH into your MythTV Master Backend and leave the window open.
6. Open a web browser, enter 'http://localhost:6544' into the address bar.
  - You can now access a number of features of the MythTV Master Backend, including APIs for all of the MythServices running on the backend
7. Open a web browser, enter 'http://localhost:6547' into the address bar.
  - You can now see information about the Frontend running on that box.

### Accessing MythTV Master Backend from Android outside of your home network via ConnectBot

1. Install [ConnectBot](https://play.google.com/store/apps/details?id=org.connectbot&feature=nav_result#?t=W251bGwsMSwyLDNd)
2. Setup an SSH connection to you MythTV Master Backend
  - user@mythtv.dyndns.org, replace with your dynamic dns entry
3. Once connected, press the Menu button and select Port Forwards
  - Setup a Local Port Forward for port 6544 to localhost:6544
4. Open MythTV for Android
  - Click PREFS
  - Create a new Away Profile
    - Enter a Name and 'http://localhost:6544/' for the address

You can now connect MythTV for Android to your MythTV Master Backend while not on your home network.