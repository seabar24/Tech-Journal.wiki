How to set a GPO to map a network drive:

First go into the group policy and right-click on the Organizational unit you wish to create the GPO for and click the first option for GPO.
Then name the GPO and right-click on the Group Policy to edit it.
Once in the editor, go to User Configuration -> Preferences -> Windows Settings -> Drive Mappings
Right click on the drive mappings and create a new mapping
set the location to the path that you wish to map the drive to
pick your letter for the drive and then move over to the common tab.
Check "Run in logged-on user's security context" and "Item-level Targeting" then go into "Targeting"
Select new item and organizational unit and put in the OU you want to target.
Make sure it is for User in OU
and then click ok and ok again to get out of the group policy and it should be set.

