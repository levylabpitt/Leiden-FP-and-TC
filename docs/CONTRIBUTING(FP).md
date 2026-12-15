# How to contribute

Thanks for taking the time to contribute!

## How can I contrubute?

1. Submit bug reports or suggestions [here](https://github.com/levylabpitt/Leiden-FP/issues).
2. I want to submit code [What do I need to know?](#What-do-I-need-to-know)

## What do I need to know?

### Project structure

```
Leiden-FP
|
+---README.md
|
+---LICENSE
|
+---FrontPanel.lvproj           #LabVIEW project containing with Application and Installer Build Specifications
|
+---\src\
|   |
│   +---\1. Sources\            #Replace this folder when Leiden Cryogenics updates their source code
|   |   |
|   |   +---FrontPanel.vi
|   |   
│   +---\Write to DSC\          #This folder contains utilities for writing data to DSC database
|       |
│       +---\FP to DSC\     
|           |
|           +---FP_to_DSC.vi\   #This is file you will insert into FrontPanel.vi
| 
+---\backups\                   #Put backups of FrontPanel.vi here
|   |
|   +---FrontPanel-X-backup.vi  #Backup of version "X"
|
+---\build support\             
|   |
|   +---fp.cfg                  #Build config for FP - see BUILDING.md
|
+---\builds\Latest              #Find the latest single file installer files here

```

### Building a new version

0. *Use LabVIEW 2019 32-bit*
1. Get new source files from Leiden Cryogenics
2. Unzip source file and find the "1. Sources" folder
3. *Replace* the "1. Sources" folder in "\Project\src\"

![](images/FP/FP-Copy-1-Sources.gif)

4. Run `build support\Remove OpenG Tools from llb.vi` on the new "1. Sources" folder. It removes the OpenG and MGI VIs that Leiden embeds in their `.llb` files, so the sources link to the installed packages instead. Do this once per import of new Leiden sources.

5. Open a backup copy of FrontPanel-X-backup.vi to see how to modify the new FrontPanel.vi

![](images/FP/FP-Project-Explorer-1.png)

![image](https://github.com/user-attachments/assets/b9ef4cdf-077f-4d53-8832-df313573c4c5)

![image](https://github.com/user-attachments/assets/4c49300b-0f64-4103-8420-c1ae11dac936)

![image](https://github.com/user-attachments/assets/333a053e-9461-4d4d-ac67-7ad7b0fad06f)

![image](https://github.com/user-attachments/assets/660077d5-1ef0-4efb-b58c-430d78f453e5)

6. Save all
7. Build and release with `Build ALL.bat` - see [BUILDING.md](BUILDING.md). The build sets the version numbers in the build specifications and produces the single-file installer, so there is no manual build or post-build step any more.

