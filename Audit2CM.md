Streamline your security response and strengthen your Configuration Manager environment with this powerful, yet simple, automation tool. Audit2CM accelerates the process of importing device hostnames from external reports into Device Collections.

## Features

* Automated Collection Population: Quickly populate Configuration Manager device collections directly from security reports, audit findings, or any hostname list.
* Rapid Remediation Cycle: Drastically cut the time from security detection to targeted action by quickly creating device collections for vulnerable or non-compliant machines.
* Precision Targeting: Ensure 100% accuracy in your deployments and updates by directly importing affected hostnames, minimizing scope creep.

## Documentation

Download all files and folders in the Audit2CM folder.

From a Powershell command line: 

.\audit2cm.ps1 -TextFilePath ".\hostnames.txt" -CollectionName "Existing Device Collection" -SiteCode "ABC"

### Parameter: TextFilePath
The full path to the text file containing the list of computer hostnames.
Each hostname should be on a new line.

### Parameter: CollectionName
The name of the Configuration Manager device collection to which devices will be added. This collection must already exist.

### Parameter: SiteCode
Your Configuration Manager site code (e.g., "P01", "MEM").


## Notes

* Ensure the target Device Collection ***already exists*** within Configuration Manager
* Ensure your Powershell settings allow for executing unsigned scripts, or have your company sign this script if required
* Copy the hostnames from your report (Excel, PDF, etc) into a notepad file, with 1 hostname per line
* Ensure the Configuration Manager console is installed on the machine where this script is executed, as it provides the necessary PowerShell module.
* The user running the script must have sufficient permissions in ConfigMgr to add devices to the specified collection.
* The script will attempt to find the device in ConfigMgr. If a hostname is not found, it will be skipped and logged.