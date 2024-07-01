_**Since v2.2.0**_

With a settings you can activate automatic emission at the use of a item.

It only work for the system dnd 5e. 


## How it works

### For DnD 5e
The players need to select their token and a target token : 
* For melee attack at range it generates a slash animation.
* For melee attack out of range or range attack it generates missile animation.
* For buff spell it generates an aura animation.
* For spell with saves it generates  a vortex animation.

## The color
### For DnD 5e
The color depends of the damage type or the spell school.

## Contribute for new system

To add new systems you can contribute to this module.
You can add a new file in `script\autoGeneration\system` folder. The class need to export this methods : 
* automationInitialisation, to handle the system hooks
* getColorsFromDamageRolls, to find a color for system damage 
* getItemIdFromTemplate, to get item id from a placed template

This class need to be import in `script\autoGeneration\automaticGeneration.service.js` on SUPPORTED_SYSTEM object with the id of the system.

