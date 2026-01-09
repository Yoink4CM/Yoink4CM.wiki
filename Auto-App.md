Create a new app in Configuration Manager using drag and drop!

<img width="625" height="130" alt="auto_app" src="https://github.com/user-attachments/assets/80f6948c-2c85-425c-8678-d1013e4b3376" />


## Documentation

Yoink4CM must already be integrated with Configuration Manager console.  Auto App will use the settings specified in: 

C:\Program Files\Yoink Software\config.ps1

Copy your installer files to the same folder as Auto App.  The .msi should be in the same folder, however dependencies can be in sub folders if that's how the vendor supplied the software.

In the above screenshot you would simply drag and drop msodbcsql.msi onto the "__Drop Apps Here" file.

<img width="647" height="605" alt="auto_app_commands" src="https://github.com/user-attachments/assets/bc6fa996-efc0-48c5-aaea-12cf41310ab2" />

Change the command line string if needed.  It will default to: 'msiexec /i "filename" /qn' but you may need to specify additional switches.  If your files were downloaded from winget, Auto App will read the silent install parameters if it detects the .yaml file.

If changing the command line string you must re-enter 'msiexec /i "filename"' followed by any arguments. 

Known arguments supplied by the MSI installer are displayed on screen for your reference.

And that's it!  The application will copy to your share and be created in Configuration Manager.