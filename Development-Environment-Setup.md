# Here is how to get started looking at the code for MythTV for Android.

## Prerequisite Downloads
1. [Eclipse for Java](http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/indigosr2)
1. [Android SDK](http://developer.android.com/sdk/index.html) 
1. Android ADT Plugin for Eclipse (installed during Android SDK installation)

## Instructions
1. Download Eclipse for Java appropriate to your environment
  - Extract to a directory of your choosing or run the installer for your environment
1. Download the Android SDK
  - Follow these [Instructions](http://developer.android.com/sdk/installing.html) to setup the Android developer tools.
  - Make sure to also follow the instructions in Step 3 to get the Android ADT Plugin for Eclipse installed.

## Start Development
1. Open a new Eclipse Workspace.
1. Click the 'Open Perspective' in the top right corner of the window, select 'Other', select 'Git Repository Exploring'. If you do not see this option you need to install 'Eclipse EGit' from 'Help | Install New Software' - Choose 'All available sites' and search for 'EGit'.
1. In the Left-hand pane, click the 'Clone a Git Repository and add the clone to this view'
1. When prompted, add this git repository in the URI field
  - git://github.com/MythTV-Clients/MythTV-Android-Frontend.git
1. When running eclipse, some users may see 'out of memory' errors. These can be solved by editing the eclipse.ini file. See: [Issue 77](https://github.com/MythTV-Clients/MythTV-Android-Frontend/issues/77) for details.

