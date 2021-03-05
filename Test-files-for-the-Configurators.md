# Existing scripts per each module

In order of usage:

* [Specification definition script](#specification-definition-script)
* [Module 3 - Material Reference Elements](#module-3---material-reference-elements)
* [Module 4 - &quot;Applied&quot; spatial specifications](#module-4---applied-spatial-specifications)
* [Kit-of-parts definition script](#kit-of-parts-definition-script)
* [Sub-assembly script](#sub-assembly-script)


## Specification definition script

Allows the user to define Zone Specifications and "Building material zone" specifications.

- Zone specifications are those that use _Reference Elements_ in order to later be _applied_ to a specific location in space.
- "Building material zone" specifications define large volumetric areas of the building where certain conditions must be respected (i.e., they are defined with a Bounding Box and certain Check Conditions. When in the Verification step, any element that is discovered within that Bounding Box will have to respect the Check Conditions).

[`\0.10 Digital Configurator\WP5 Reference Implementation\5.7 Implementation\01_Specifications\Specification definition.gh`](https://mottmac.sharepoint.com/:u:/r/sites/PlatformDesignProgramme/Shared%20Documents/0.10%20Digital%20Configurator/WP5%20Reference%20Implementation/5.7%20Implementation/01_Specifications/Specification%20Definition.gh?csf=1&web=1&e=Vqcbiv)

![image](https://user-images.githubusercontent.com/6352844/110133536-52bb4a00-7dc4-11eb-9cac-783fbc4ab4a8.png)



## Module 3 - Material Reference Elements

Enables the creation of the material _Reference Elements_ (`centreLines`/`centreSurfaces`, depending if element is a `beam` or `column` / `floor`).

The script currently simulates the creation of the reference elements. The logic that extracts the Reference Elements from a plan layout is still to be implemented.

[`\0.10 Digital Configurator\WP5 Reference Implementation\5.7 Implementation\02_Design Configurators\chapter3.gh`](https://mottmac.sharepoint.com/:u:/r/sites/PlatformDesignProgramme/Shared%20Documents/0.10%20Digital%20Configurator/WP5%20Reference%20Implementation/5.7%20Implementation/02_Design%20Configurators/chapter3.gh?csf=1&web=1&e=yesPzS)


![image](https://user-images.githubusercontent.com/6352844/110129354-c60e8d00-7dbf-11eb-9854-7c2f770381fc.png)


## Module 4 - "Applied" spatial specifications

Given input _Reference Elements_ and Zone specifications, returns the "Applied" spatial specifications.

[`\0.10 Digital Configurator\WP5 Reference Implementation\5.7 Implementation\02_Design Configurators\chapter4.gh`](https://mottmac.sharepoint.com/:u:/r/sites/PlatformDesignProgramme/Shared%20Documents/0.10%20Digital%20Configurator/WP5%20Reference%20Implementation/5.7%20Implementation/02_Design%20Configurators/chapter4.gh?csf=1&web=1&e=xDloyc)


![image](https://user-images.githubusercontent.com/6352844/110131141-c019ab80-7dc1-11eb-9d7b-88e7a11acc6d.png)

## Kit-of-parts definition script

This scripts takes input geometries, as designed by engineers/architects/others,
and uses them to define Beam, Column and Floor objects. These will become the kit-of-parts.

Additionally, this particular scripts allows to parametrically and interactively define certain properties of those objects (e.g. their cross sections).  
Please note that the interactive UI control of the elements is offered only for Steel Beams and Columns.

[`\0.10 Digital Configurator\WP5 Reference Implementation\5.7 Implementation\02_Design Configurators\KitOfPartsDefinition.gh`](
https://mottmac.sharepoint.com/:u:/r/sites/PlatformDesignProgramme/Shared%20Documents/0.10%20Digital%20Configurator/WP5%20Reference%20Implementation/5.7%20Implementation/02_Design%20Configurators/KitOfPartsDefinition.gh?csf=1&web=1&e=OV3mEV)

![image](https://user-images.githubusercontent.com/6352844/110134120-f6a4f580-7dc4-11eb-8484-211191be199c.png)


## Sub-assembly script

Given the inputs:
- Kit-of-parts objects
- All specifications that should be verified ("applied" or "non-applied")

this scripts _Verifies_ the input objects using the given specifications.  
Results are returned and displayed on the screen.

[`\0.10 Digital Configurator\WP5 Reference Implementation\5.7 Implementation\04_Sub Assembly Configurators\SubAssemblyConfigurator_building.gh`](https://mottmac.sharepoint.com/:u:/r/sites/PlatformDesignProgramme/Shared%20Documents/0.10%20Digital%20Configurator/WP5%20Reference%20Implementation/5.7%20Implementation/04_Sub%20Assembly%20Configurators/SubAssemblyConfigurator_building.gh?csf=1&web=1&e=DmuTAz)

![image](https://user-images.githubusercontent.com/6352844/110137101-5fda3800-7dc8-11eb-8e08-5194b1f5b29d.png)
