# How to contribute

Thanks for taking the time to contribute!

## How can I contrubute?

1. Submit bug reports or suggestions [here](https://github.com/levylabpitt/Leiden-FP/issues).
2. I want to submit code [What do I need to know?](#What-do-I-need-to-know)

## What do I need to know?

### Project structure

```
Leiden-TC
|
+---README.md
|
+---LICENSE
|
+---TC.lvproj           #LabVIEW project containing with Application and Installer Build Specifications
|
+---\src\
|   |
│   +---\1. Sources\            #Replace this folder when Leiden Cryogenics updates their source code
|   |   |
|   |   +---TC.vi
|   |   
│   +---\Write to DSC\          #This folder contains utilities for writing data to DSC database
|       |
│       +---\TC to DSC\     
|           |
|           +---TC_to_DSC.vi\   #This is file you will insert into TC.vi
| 
+---\backups\                   #Put backups of TC.vi here
|   |
|   +---TC-X-backup.vi  #Backup of version "X"
|
+---\build support\             
|   |
|   +---tc.cfg                  #Build config for TC - see BUILDING.md
|
+---\builds\Latest              #Find the latest single file installer files here

```

### Building a new version

0. *Use LabVIEW 2019 32-bit*
1. Get new source files from Leiden Cryogenics
2. Unzip source file and find the "1. Sources" folder
3. *Replace* the "1. Sources" folder in "\Project\src\"

![](images/TC/TC-Copy-1-Sources.gif)

4. Run `build support\Remove OpenG Tools from llb.vi` on the new "1. Sources" folder. It removes the OpenG and MGI VIs that Leiden embeds in their `.llb` files, so the sources link to the installed packages instead. Do this once per import of new Leiden sources.

5. Open a backup copy of TC-X-backup.vi to see how to modify the new FrontPanel.vi (See screenshots below)

![](images/TC/TC-Project-Explorer-1.png)

![image](https://github.com/user-attachments/assets/5a9b42cc-a7d6-4bd3-be39-461343f0f81d)

![image](https://github.com/user-attachments/assets/94a273dc-f8cf-4656-a05f-664b078ace0b)

![image](https://github.com/user-attachments/assets/37e934e8-2464-410f-ba33-52a30b7a5516)

![image](https://github.com/user-attachments/assets/3b2a4780-8915-474c-a31b-74b281ce7342)

![image](https://github.com/user-attachments/assets/6eb5154f-8744-4f2a-88a8-c388ced94bb4)

6. Save all

7. Build and release with `Build ALL.bat` - see [BUILDING.md](BUILDING.md). The build sets the version numbers in the build specifications and produces the single-file installer, so there is no manual build or post-build step any more.

