# Contents

Oliverbot has commands that let you update and view you current setup within the discord, (assuming you are setup inside the database). If you are not registered see [Registration](#registration).

[Registration](#registration)

[Commands](#commands)
   - [Help](#help)
   - [Whats My ID?](#whatsmyid)
   - [Overview](#overview)
   - [Assign](#assign)
   - [List](#list)
      - [Badges](#listbadges)
      - [Sails](#listsails)
      - [Main Sails](#listmainsails)
      - [Weapons](#listweapons)

[Item Types](#item-types)
   - [Ship](#ship)
   - [Personal](#personal)
      - [Primary](#primary-weapons)
      - [Secondary](#secondary-weapons)
      - [Melee](#melee)
      - [Special](#special)

# Registration

To register your steam and discord accounts, simply contact me **Archie the inventor#4744** on discord with your steamID.

### Notes

- Ideally have your steam account linked with your discord account, as this makes it easier to ensure you are entered into the database correctly.
- You can only have **one** steam account linked to **one** discord account at any give time

# Commands

## Help

Lists a menu with all of the available features, as well as an example of how to use them. You can call help on each available feature to get a response of what it does.

Usage example(s): `;Alternion Help`, `;Alternion Help ListBadges`

Result(s):

![Oliverbot Help](Images/OliverbotIntegration/help.PNG)

![Oliverbot Help 2](Images/OliverbotIntegration/helplistbadges.PNG)

## WhatsMyID

This command will tell you what your alternion ID is.

Usage example: `;Alternion WhatsMyID`

Result:

![Whats My ID?](Images/OliverbotIntegration/whatsmyid.png)

## Overview

This command will list an overview of your currently equipped loadout.

Usage example: `;Alternion Overview`

Result:

![Oliverbot Overview](Images/OliverbotIntegration/overview.PNG)

## Assign

This command lets you assign a new item to your currently equipped list, each item counts as it's own category, so I will attach an example of several options below:

Usage example(s): `;Alternion Assign Badge Ice`, `;Alternion Assign Sail csharpSkin`, `;Alternion Assign MainSail cSharpMainSkin`, `;Alternion Assign musket musket_royal`, `;Alternion Assign duckfoot duckfoot_diamond`

Result(s):

![Oliverbot Badge Assign](Images/OliverbotIntegration/assignice.PNG)
![Oliverbot Sail Assign](Images/OliverbotIntegration/assignsail.PNG)
![Oliverbot Main Sail Assign](Images/OliverbotIntegration/assignmainsail.PNG)
![Oliverbot navy flag Assign](Images/OliverbotIntegration/assignNavyFlag.PNG)
![Oliverbot pirate flag Assign](Images/OliverbotIntegration/assignPirateFlag.PNG)
![Oliverbot Main Sail Assign](Images/OliverbotIntegration/assignSwivel.PNG)
![Oliverbot Musket Assign](Images/OliverbotIntegration/assignmusket.PNG)
![Oliverbot Duckfoot Assign](Images/OliverbotIntegration/assignduckfoot.PNG)

## List

### ListBadges

This command will list all the **Restricted** Badges that you have access to.

Usage example: `;Alternion ListBadges`, `;Alternion ListBadges public`

Result:

![Oliverbot ListBadges](Images/OliverbotIntegration/listbadges.PNG)
![Oliverbot ListBadges](Images/OliverbotIntegration/listbadgespublic.PNG)

### ListSails

This command will list all the **Restricted** Sails that you have access to.

Usage example(s): `;Alternion ListSails`, `;Alternion ListSails public`

Result:

![Oliverbot ListSails](Images/OliverbotIntegration/listsails.PNG)
![Oliverbot ListSails](Images/OliverbotIntegration/listsailspublic.PNG)

### ListMainSails

This command will list all the **Restricted** Main Sails that you have access to.

Usage example: `;Alternion ListMainSails`, `;Alternion ListMainSails public`

Result:

![Oliverbot ListMainSails](Images/OliverbotIntegration/listmainsails.PNG)
![Oliverbot ListMainSails](Images/OliverbotIntegration/listmainsailspublic.PNG)

### ListWeapons

This command will list all the **Restricted** Weapon skins that you have access to.

Usage example: `;Alternion ListWeapons`

Result:

![Oliverbot ListWeapons](Images/OliverbotIntegration/listweapons.PNG)

# Item Types

## Ship

- Sail `sail`
- MainSail `mainsail`
- Cannon `cannon`
- Navy Flag `navyflag`
- Pirate Flag `pirateflag`
- Swivel `swivel`

## Personal

- Badge `badge`
- GoldMask `goldmask`

### Primary Weapons

- Musket `musket`
- Blunderbuss `blunderbuss`
- Nockgun `nockgun`
- Handmortar `handmortar`

### Secondary Weapons

- StandardPistol `pistol`
- ShortPistol `shortpistol`
- Duckfoot `duckfoot`
- MatchlockRevolver `matchlock`
- AnnelyRevolver `annely`

### Melee

- Axe `axe`
- Rapier `rapier`
- Dagger `dagger`
- Bottle `bottle`
- Cutlass `cutlass`
- Pike `pike`

### Special

- Tomahawk `tomahawk`
- Spyglass `spyglass`
- Grenade `grenade`
- Rum `healitem`
- TeaCup `teacup`
   - TeaWater `teawater`
- Bucket `bucket`
- Hammer `hammer`
- Atlas `atlas`