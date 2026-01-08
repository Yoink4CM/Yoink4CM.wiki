Create a new package in Configuration Manager using drag and drop!


## Documentation

Yoink4CM must already be integrated with Configuration Manager console. Auto Package will use the settings specified in:

C:\Program Files\Yoink Software\config.ps1

Copy your installer files to the same folder as Auto Package. The .exe should be in the same folder, however dependencies can be in sub folders if that's how the vendor supplied the software.  If you downloaded the installer from Winget, you can copy the .yaml file as well to attempt to grab the silent install parameters.

<img width="612" height="117" alt="auto_package" src="https://github.com/user-attachments/assets/709b1048-8585-4a7b-9582-ca756767347b" />

In the above screenshot you would simply drag and drop Dell-On-Screen-Display file onto the "__Drop Apps Here" file.

If necessary, specify the command line string if the .yaml file is not found or doesn't contain the install parameters.  It will default to: 'filename.exe' but you will need to specify additional switches.

And that's it! The package will copy to your share and be created in Configuration Manager.