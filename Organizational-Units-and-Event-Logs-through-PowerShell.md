# Creating OU's + Moving Items through PowerShell
In this case, we are using PowerShell from AD through MGMT01. MGMT is our Windows Server with GUI and AD is our Active Directory server through command line. Use this command to create Organizational Units in AD that will then appear in the GUI under Active Directory Users and Computers.

![image](https://user-images.githubusercontent.com/71162295/227820806-f5ab7595-281f-447a-85d6-3219702e6ff6.png)

Then to Move Objects within an OU (make sure to know the OU path you want to send an Object to), use this command. It should then be moved into the OU on GUI, just need to refresh if it doesn't show up immediately.

![image](https://user-images.githubusercontent.com/71162295/227822054-c3dc8dab-92c0-42c8-a443-8f38a4877302.png)

The target path in this example is set to the OU Software Deploy. This can also be done with other objects such as Users, though that would require changing the Get-AD to User and the specified User you want moved. 

# Deleting OU's through PowerShell
For Deleting an OU it can be tricky. AD prevents against accidental deletion of an OU so there is some extra steps before you can delete an OU. First is setting the Accidental Deletion Prevention to false within PowerShell. ($ou in this case is the path of the OU that you want to delete).

![image](https://user-images.githubusercontent.com/71162295/227822911-1f083394-b907-4bf0-ab51-8cde062c2984.png)

With the accidental deletion prevention down, you can now delete the specified OU using this command.

![image](https://user-images.githubusercontent.com/71162295/227823388-81241239-cedc-4dc4-a84e-664d00d790d8.png)

Verbose is used to give a message of what's happening, which is confirming that it's deleting the OU.

# Event Logs through PowerShell
Searching through the Event Log in PowerShell works parallel to the GUI version. It uses the same Log Names and entries across the GUI and command line. You can see the list using this command.

![image](https://user-images.githubusercontent.com/71162295/227824070-17396bbe-ab16-439b-b3ff-056be6358816.png)

You can check a specific log with the latest entries using this command.

![image](https://user-images.githubusercontent.com/71162295/227824360-f522a235-3a3c-4ce7-9a3b-24c493f05d96.png)

This shows the last 10 entries from the System logs. This can be done with Applications, PowerShell, and etc.

It's also helpful to use filters to get a specific log. In order to get a log for a System install, I used these filters in order to show the specific log from its Instance ID. As well as the EntryType to narrow it down from an Error log to an Information entry.

![image](https://user-images.githubusercontent.com/71162295/227824569-de312fb4-1bb8-4417-80c8-430c136c6b3d.png)

