This tutorial will walk you through the process of creating a custom map pack

## Video Tutorial
*coming soon*

## Text Tutorial
1. Go to your custom level folder, this will most likely be `~\A Dance of Fire and Ice\CustomSongs\`
2. Create a new folder, this folder will be the root for your map pack. The name does not matter but try to make it something easily recognizable
3. Inside this new folder create a new file ending in `.pack` ([How to change a file extenion](https://helpdesk.flexradio.com/hc/en-us/articles/204676189-How-to-change-a-File-Extension-in-Windows)). The file name again does not matter, but try to name it the same as the folder
4. Open the pack file in notepad or any other text editor and paste in the [following](https://pastebin.com/raw/GRd0zAJk) and edit the data to your liking (Note: difficulty should be a number between 1 and 8 and color should be a valid hex color code)
5. If you want to add images you can add an `image` and `icon` property to the config with the filename of the image (including extension) like [this](https://pastebin.com/raw/9GBX2TDB)
6. Everything is setup now! To add levels to your pack you can create a new folder inside your pack folder and add the `.adofai` file + any other files in there the same way you would add levels normally (Make sure there is a `main.adofai` file in each of the level folders!!!)