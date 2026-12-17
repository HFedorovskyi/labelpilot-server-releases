# LabelPilot Server — releases

Installers and signed update packages of **LabelPilot Server**, the on-premises server of the LabelPilot weighing and labelling system.

- Product and documentation: https://labelpilot.tech
- Customers download the server installer in the customer cabinet on labelpilot.tech.
- Installed servers update themselves from this repository (**Settings → Updates**). Update packages (`.lpupdate`) are signed; a server installs only packages signed by LabelPilot.
- Releases are built, signed and published by the workflow in `.github/workflows/release.yml`, each after the owner's approval.

LabelPilot is proprietary software (© Hryhorii Fedorovskyi, Hilden, Germany). This repository holds release files only; the source code is not published. Use is governed by the LabelPilot licence agreement shown by the installer.
