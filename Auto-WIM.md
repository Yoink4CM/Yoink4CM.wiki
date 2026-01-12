Upload a .wim file to Configuration Manager using drag and drop!

<img width="612" height="119" alt="image" src="https://github.com/user-attachments/assets/d695e425-f58b-4e82-bd9e-cb71e471e95f" />


## Documentation

Auto WIM will reference your yoink4cm settings to determine network share, site code and distribution points.  It will also request admin privileges temporarily to inspect the specified WIM file to determine name and version.  

By default, image # 1 is selected.

If your WIM file contains Windows 11 Education, Pro, Enterprise, etc. you can modify line # 19 to an different index number of your choosing to ensure the name appears correctly in Configuration Manager console and on your share.