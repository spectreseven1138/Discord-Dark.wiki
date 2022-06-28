Commands are client-side and are invoked using the main command /dd

## Screenshot
##### Syntax: `/dd screenshot <name (optional)>`
##### Example: `/dd screenshot First diamonds`

Takes a screenshot and uploads it to the configured channel. Screenshots are taken directly from the framebuffer, and therefore don't store a file to the disk.

Available configuration:
- Channel ID in which to send screenshots
- Hide HUD in screenshot
- Hide Hand in screenshot

## Marklocation
##### Syntax: `/dd marklocation <name>`
##### Example: `/dd marklocation Nether fortress`

Marks the player's current location in the configured channel along with the dimension, biome, and a screenshot.

Available configuration:
- Channel ID in which to send locations
- Hide HUD in screenshot
- Hide Hand in screenshot

## Findlocation
##### Syntax: `/dd findlocation <query>`
##### Example: `/dd findlocation base`

Searches the location channel for locations previously stored using `marklocation`, and outputs the first one with a name containing \<query>. The query is not case sensitive.

Available configuration:
- Channel ID in which to find locations