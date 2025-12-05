Cleanse your Active Directory of stale computers with CleanAD, giving you full control over how long devices can remain inactive before removal.

In short, CleanAD will identify computers which haven't been logged to and optionally move them to a temporary holding OU where they can be disabled or deleted.

## Features

* Target Specific OUs: Define the specific Organizational Unit (OU) in Active Directory that you want to scan for stale computers.
* Generate Comprehensive Reports: Before making any changes, create a detailed report of all computers that meet the criteria for removal. This allows you to review the affected devices and prevent accidental deletions.
* Move to Filtered OU: Automatically move stale computers to a designated filtered OU. This isolates the devices, allowing you to easily disable or delete them as part of your cleanup process.
* Flexible Removal Process: Choose to either run a report-only scan or a full move-and-filter action. This flexibility gives you complete control over your Active Directory cleanup.

## Prerequisites

Ensure the following:

* Administrator’s account has access to move and modify computers in Active Directory
* Computer has ability to run unsigned Powershell scripts (or sign the script if needed)
* Computer has network access with visibility to Active Directory

## Instructions 

Download and extract Essentials Package files. Open the newly created folder and drill down to the CleanAD folder.

Right click on config.ps1 and open with Notepad or a similar text editor.

Specify values for the 3 variables located in config.ps1.

* $DaysInactive – determine how many days should have passed since a computer was last logged into before filtering it out. EG 365 would be 1 year.
* $SearchOU – specify the OU and domain you wish to find the old devices. EG if the path is test.yourdomain.com/Computer-Accounts/labs, set this variable to “OU=labs,OU=Computer-Accounts,DC=test,DC=yourdomain,DC=com”
* FilteredOU – specify the OU and domain you wish to move the old devices to so they can be deleted or disabled. EG if the path is test.yourdomain.com/Computer-Accounts/filtered, set this variable to “OU=filtered,OU=Computer-Accounts,DC=test,DC=yourdomain,DC=com”
Save the config.ps1 file when ready.

Finally, running “document_old_pcs.ps1” will generate a list of computers in an xls file that will be affected but will not move them. You can use this to verify the targeted OU generates the expected results.

Running “filter_old_pcs.ps1” will generate the same xls file while also moving the computers in Active Directory.