## December 8, 2026
* Fixed several bugs in the installer and main Yoink4CM loop logic
* Added the ability to delete stale Yoink4CM packages that are still deployed
 - if automatic deployment to a test device collection was enabled, apps and packages would previously not delete and it could be cumbersome to manually clean up the deployments.

## April 2, 2026
* Not a bug fix - prepopulated some additional common apps into Yoink4CM monthly and quarterly download scripts as requested from a user

## March 19, 2026
* integrate_with_ConfigMgr (run as administrator).bat - added code to detect console in "C:\Program Files (x86)\Microsoft Endpoint Manager" or "C:\Program Files (x86)\Microsoft Configuration Manager" 

## December 5, 2025

* yoink4cm\yoink4cm.ps1 - fixed naming issue for device collections when building MSIX packages
* yoink4cm\update.ps1 - pointed update checking script to this repo, migrating from old yoink4cm server