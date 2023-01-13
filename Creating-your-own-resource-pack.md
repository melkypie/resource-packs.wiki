# How to create your own Resource pack

1. Download the [sample-vanilla](https://github.com/melkypie/resource-packs/archive/sample-vanilla.zip) or any other [resource pack](https://github.com/melkypie/resource-packs/wiki/Resource-packs-hub) you want to modify. 
2. Edit the images while keeping the image sizes, folder and file structure the same. Most pack creators use software like Photoshop or GIMP.
>⚠️**DO NOT PUT OR EDIT YOUR RESOURCE PACK INSIDE `.runelite/resource-packs-repository` OR IT WILL GET DELETED.** 
> The plugin overwrites what's in the folder whenever runelite, the plugin or even the packs themselves get updated.
3. To apply it, follow the guide on [[Using a custom pack (not from the hub)]]


> Feel free to join the [discord](https://discord.com/invite/DsDhUz4NNN)'s #creation channel for feedback or to share your work-in-progress.

# Frequently Asked Questions

### I want to edit just my inventory background (or some other sprite), how do I go about doing it?

Follow the guide above and then edit the `resizable_mode/side_panel_background.png` or `fixed_mode/side_panel_background.png` (depending on what you use) while deleting everything else and just leaving the files you edited (even folders)

**Note:** The resizable mode transparent background (Resizable - Modern layout) is not changeable as it uses `dialog/background_brighter.png` and that changes a lot of other UI elements. You can't change the opacity either, only the color and the used texture. 

### Is it possible to change the size or positioning of the sprite?

Changing the size may result in unwanted consequences as the sprite being stretched out/squished but some sprites adjust to it well, so it is a matter of experimenting with the specific sprite.

Changing the position within the transparent space of the image should be fine most of the time but changing size of the sprite and then positioning it differently will most likely cause what was mentioned above.

### Can we use semi-transparent sprites?

No there is no way to use semi-transparent sprites as OSRS does not support them. You can only use fully opaque or fully transparent sprites (Both of them together is also fine). Everywhere where you see semi transparency it is just a color with opacity changed.

### Can we delete any of the unused sprites/folders?

Yes you can freely delete any of the sprites or their folders. In fact it is best to do so in case Jagex changes said sprite to something different. Any sprites that will not be found in your resource pack will just use the vanilla sprite.

### Can I change the chat text color and/or NPC dialog text color?

You can change the chat text color to be more visible with your pack. You can do this via the _in-game_ settings (Settings > Chat > Chat Colour).

However, you cannot change NPC dialog text colors. 

### Why can this X sprite not be changed?

Most of the time it will be that said sprite was not seen anywhere in game and so it hasn't been made available for editing. If you find any such sprites, submit an issue for it to be added.

Although in some other cases there could be a way to abuse editing sprites which is the reason for any safezone/PVP sprites. If you are unsure if it falls within that category you can always ask me on discord.

## How do I submit my pack to the resource packs hub?

The best way to do that is to fork the plugin, make a branch containing your new pack and make a pull request. Check [[the wiki's guide on how to do by using GitHub Desktop|Submitting a Resource pack to the Hub using GitHub Desktop]].

The easiest way is to come to the [discord](https://discord.com/invite/DsDhUz4NNN) and upload your pack as a .zip in #creation. Please check the [[wiki's guide on how to ZIP your pack|Submitting a Resource pack to the Hub by uploading a .zip to discord (not recommended)]] to make it easier to upload.






