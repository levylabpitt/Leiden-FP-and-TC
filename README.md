# Leiden-FP-and-TC
 
## Leiden Cryogenics TC

![image](https://user-images.githubusercontent.com/26659428/166695572-6d5f50e6-29b1-43ef-a491-c562ad4d54a5.png)

TC is a LabVIEW program for temperature control and monitoring of [Leiden Cryogenics](https://leiden-cryogenics.com/) dilution refrigerators.

## Leiden Cryogenics FP

![image](https://user-images.githubusercontent.com/26659428/166695683-bdd6281b-eae0-45cb-81a9-2354e24a67c4.png)


FP is a LabVIEW program for controlling and monitoring the gas handling system and pulse tubes of [Leiden Cryogenics](https://leiden-cryogenics.com/) dilution refrigerators.

## Installation

Download the installer from the [releases page](https://github.com/levylabpitt/Leiden-FP-and-TC/releases): the latest `LEIDEN FP` release for FrontPanel, the latest `LEIDEN TC` release for TC. FP, TC and the API package are released separately, so the release GitHub marks "Latest" is just whichever was released most recently.

## Usage

See documentation _here_ (TC.pdf?)

## Building

FP, TC and the LEIDEN API package are built and released with `Build ALL.bat`. See [docs/BUILDING.md](docs/BUILDING.md).

## Contributing

- [TC Instructions](https://github.com/levylabpitt/Leiden-TC/blob/master/docs/CONTRIBUTING.md) (ca. 3/2021) 
- [FP Instructions](https://github.com/levylabpitt/Leiden-FP-and-TC/blob/main/docs/CONTRIBUTING(FP).md) (ca. 2/2025)

## Authors
- Sasha Usenko (sasha@leidencryogenics.com) is the author of the FrontPanel and TC project
- Patrick Irvin (p.irvin@levylab.org) has contributed code to log data to a PGSQL database, added remote control methods (via ZMQ server), and build the Inno Setup installer.

## License
[BSD-3](https://choosealicense.com/licenses/bsd-3-clause/)
