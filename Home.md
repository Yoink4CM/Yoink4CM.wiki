## Table of Contents
* Yoink4CM - scroll down
* [AD Compliance Guard](https://github.com/Yoink4CM/Yoink4CM/wiki/AD-Compliance-Guard)
* [Audit2CM](https://github.com/Yoink4CM/Yoink4CM/wiki/Audit2CM)
* [Auto App](https://github.com/Yoink4CM/Yoink4CM/wiki/Auto-App)
* [Auto OSUP](https://github.com/Yoink4CM/Yoink4CM/wiki/Auto-OSUP)
* [Auto Package](https://github.com/Yoink4CM/Yoink4CM/wiki/Auto-Package)
* [Auto WIM](https://github.com/Yoink4CM/Yoink4CM/wiki/Auto-WIM)
* [CleanAD](https://github.com/Yoink4CM/Yoink4CM/wiki/CleanAD)
* [Bug fixes](https://github.com/Yoink4CM/Yoink4CM/wiki/Bug-Fixes)

## Prerequisites for Yoink4CM

Ensure the following:

* Winget is installed on Sysadmin’s computer by typing winget at command prompt and pressing enter
* Sysadmin’s computer can run unsigned Powershell scripts, or can sign the scripts that will be downloaded
* [Configuration Manager Powershell cmdlets are installed](https://learn.microsoft.com/en-us/powershell/sccm/overview?view=sccm-ps) on Sysadmin’s computer (typically already available on a machine with Configuration Manager Console already installed)
* Sysadmin’s PC which is running Configuration Manager Console can access Configuration Manager Primary Site
* Sysadmin’s account has permission to add packages and applications to Configuration Manager Primary Site
* Sysadmin’s account has access to the network share the packages will reside on
* Notepad++ is helpful but not required – it will allow direct editing of configuration files in C:\Program Files\Yoink Software\

## File Locations Affected

Yoink4CM will make the following folder and copy its files to C:\Program Files\Yoink Software\

It will also copy "Yoink Software.xml" to:
C:\Program Files (x86)\Microsoft Configuration Manager\AdminConsole\XmlStorage\Extensions\Actions\3ad39fd0-efd6-11d0-bdcf-00a0c909fdd7\Yoink Software.xml

and

C:\Program Files (x86)\Microsoft Configuration Manager\AdminConsole\XmlStorage\Extensions\Actions\d2e2cba7-98f5-4d3b-bc2f-b670f0621207\Yoink Software.xml

The above 2 locations are to extend the Packages menu and the Applications menu in Configuration Manager.

To Uninstall Yoink4CM, simply delete the above 2 copies of Yoink Software.xml as well as "C:\Program Files\Yoink Software\", then restart your Configuration Manager console.

## Instructions

Download and extract Yoink4CM files. Open the newly created folder, right click on “integrate_with_ConfigMgr (run as admin)” and run it as Administrator.

Without admin rights, the integrate batch file will not be able to write to:

"C:\Program Files\Yoink Software\"

or

"C:\Program Files (x86)\Microsoft Configuration Manager\AdminConsole\XmlStorage\Extensions\Actions\"


You will be prompted for:

* Site Code
* Network share name
* Distribution Point Group name to distribute software to
* Device Collection ID if you wish to enable automatic test deployments (just press 1 if you wish to skip this step)

Integration is complete! You’ll now be able to browse to Applications or Programs, right click on open space, and use Yoink4CM from the context menu.

The above settings will be stored in C:\Program Files\Yoink Software\config.ps1 should you wish to edit them.

## Variables

The following variables can be modified:

$Sitecode = “ABC:”
Your company’s site code

$networkshare = “\\\Your Software Share\Configuration Manager\Auto Update\”
This is the network share your Configuration Manager instance stores your content before uploading it to your distribution points. The script will automatically create monthly subfolders within the Auto Update folder so please don’t put other apps or packages in \Auto Update\.

$CollectionID = "ABC00001"
Specify this if you wish to enable automatic deployment of packages / applications to a test collection. Enter “1” if you don’t wish to enable auto deployments.

$DistributionPointGroup = "On Prem DPs"
Enter the name of the distribution point packages and applications should be automatically distributed to.

## Adding New Apps To Your Workflow

[Example Video On YouTube - right click and open in new tab](https://www.youtube.com/watch?v=KxDeebGqss8)

Within the Applications or Packages nodes, right click, select Yoink Software, then select either Edit Monthly software installer list or Edit Quarterly software installer list.

You can add as many applications to the script as you like. To search the Winget repository you must first bring up a command prompt. Next, search Winget for the app you’re looking for. Here’s an example to search all Adobe products:

winget search Adobe

Note the ID of the application you’re looking for and add a new winget download line in the script under the monthly or quarterly section. For example:

& winget download Adobe.Acrobat.Reader.64-bit -d $Tempfolder --accept-package-agreements --accept-source-agreements

Once completed, save the file. Yoink4CM will download the new software next time it’s activated.