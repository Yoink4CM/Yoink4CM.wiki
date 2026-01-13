Upload an extracted ISO folder to Configuration Manager as an Operating System Update Package using drag and drop!

<img width="603" height="114" alt="image" src="https://github.com/user-attachments/assets/171a4f87-773f-46c3-a70c-d58348183937" />

## Documentation

Copy your extracted Windows ISO folder to Auto OSUP, then drag the folder to the Drop Folder Here icon.

Auto OSUP will reference your Yoink4cm settings to determine network share, site code and distribution points. It will also request admin privileges temporarily to inspect the specified install.wim file to determine name and version.

By default, image # 1 is selected.

If your ISO file contains Windows 11 Education, Pro, Enterprise, etc. you can modify line # 30 to an different index number of your choosing to ensure the name appears correctly in Configuration Manager console and on your share.