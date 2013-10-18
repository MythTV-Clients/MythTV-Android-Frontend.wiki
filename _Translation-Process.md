<!---
NOTE: This Wiki is referenced in the MythTV Android Frontend source,
DO NOT CHANGE its name!!!
--->
###*MythTV Android Frontend* Translations (I18N)

The project welcomes users willing to translate the
strings used in the application.

The followins steps are recommended:

1. Check *GitHub* for [existing translations](https://github.com/MythTV-Clients/MythTV-Android-Frontend/tree/master/res)
 - Look for directories under the above like: `values-de` (the German translations)
 - Under the directory, look for a file named `strings.xml`
1. Check for
 - Open translation [*issues*](https://github.com/MythTV-Clients/MythTV-Android-Frontend/issues?labels=translations&page=1&state=open)
 - Closed translation [*issues*](https://github.com/MythTV-Clients/MythTV-Android-Frontend/issues?labels=translations&page=1&state=closed)
1. If there are no existing translations or history of plans to create them,
 - Create a new [*issue*](https://github.com/MythTV-Clients/MythTV-Android-Frontend/issues/new)
 - For the `Title`, use "Add \<new language\> translation"
 - A developer will set the `translations` *Label*
 - This will track the submission and alert others that it's in progress
 - By using the *issues* list, contributors can talk to others, perhaps splitting the job of translating in half...

####Submitting the new (or updated) translations

There are two ways to submit translations work:

1. In *GitHub*, create a `fork` (preferred)
 - Complete the translation in the private copy of [strings.xml](https://github.com/MythTV-Clients/MythTV-Android-Frontend/blob/master/res/values/strings.xml)
 - Issue a `Pull Request`
1. Get a copy of [strings.xml](https://github.com/MythTV-Clients/MythTV-Android-Frontend/blob/master/res/values/strings.xml), the default translations file
 - Using any editing tool (that supports the character set of interest,) complete the translation
 - Paste the new `strings.xml` file to the newly created issue

A developer will merge the new translation with the official source.

####And most important, thanks for helping the *MythTV Android Frontend* project!!!
