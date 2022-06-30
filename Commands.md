Commands are client-side and are invoked using the main command /dd

## Send
Syntax: `/dd send <method> <name (optional depending on config)>`

Example: `/dd send screenshot First diamonds`

Sends an embed to a Discord channel using one of the configured send methods. Two send methods are configured by default: `location` and `screenshot`.

Available Method configuration:
- Command identifier (keyword used to trigger the method)
- Guild ID | ID of the Discord guild to use, overrides the default guild ID if set
- Channel ID | ID of the Discord channel to use, overrides the default channel ID if set
- Embed colour | Colour of the embed
- Use dimension colour | The embed will be coloured based on the current dimension instead of `Embed colour` (Overworld = green, Nether = red, End = purple)
- Play sound | Play a sound when triggered
- Require name | Require the `<name>` parameter to be inputted with the command
- Notify other players | Notify other players in chat when triggered (they do not need to have the mod installed)
- Inline fields | Use inline fields for the embed
- Display name | Show the name inputted with the command as the embed's title
- Display player | Show the name and icon of the player as the embed's author
- Display screenshot | Take a screenshot and display it as the embed's image (takes an image directly from the framebuffer, so no file is stored)
- Hide HUD | Hide the HUD in screenshots
- Hide hand | Hide the player hand in screenshots
- Field info / Footer info | A list of values to be displayed in the embed fields / footer respectively (available values: `name`, `player`, `coords`, `biome`, `dimension`)

## Find
Syntax: `/dd find <method> <query>`

Example: `/dd find location Nether fortress`

Searches sent embeds within the channel of `<method>` (see above), and outputs information on the first one found with a name containing `<query>`. The query is not case-sensitive. Embeds not sent by `<method>` may be found if they are within the same channel.