# Submitting your pack to resource packs hub (recommended)
### Prerequisites
 - Your pack must be around 25% original. If your pack doesn't satisfy the below conditions you are still free to share the pack (as a .zip) in #shared-packs on [discord](https://discord.com/invite/DsDhUz4NNN).
	 - ✅OK: Original colour scheme (not just another dark mode pack with some changed colour accents, but we will accept packs that are well-made recolours of the vanilla pack e.g. like Dark Vanilla or Pink Vanilla)
	 - ✅OK: Original skill icons
	 - ✅OK: Original tab stone icons
	 - ✅OK: Original Gameframe style (like Pixelscape)
	 - 🚫NOT OK: Just the chatbox or inventory background changed (i.e. your pack contains just a few unique files)
	 - 🚫NOT OK: Packs that are just mix of other packs that are already available (or you just edited someone else's work).
 - If you have taken any assets from other packs, please make sure the pack creator is fine with you using them in your pack.
 - ⚠️ Your pack should not contain any sprites that are not modified or any other files that are not required for the pack to work. Most new pack creators accidentally leave in Photoshop files or leave in whole unchanged folders from the sample-vanilla pack. We require you to remove these before submitting.
 - Have a github account and [GitHub Desktop](https://desktop.github.com/) installed

### Steps

> ⚠️ Please DO NOT neglect these first three steps. More often than not, new pack creators leave these details unchanged from the pack they yoinked and we have to manually change them. You can edit the pack.properties, color.properties and README.md in any text editor like Notepad or VS Code.
1. Fill out your `pack.properties` file and place it in the root folder (the folder which contains all your folders to sprites).
    <details>
        <summary>pack.properties</summary>

    - `displayName` - this is a human friendly name of your pack, that will be visible in the hub
    - `compatibleVersion` - version of plugin your pack is compatible with (e.g. 1.4.8)
    - `author` - name of the pack creator
    - `tags` - these will be used when people search for packs to display your pack (your pack's name is already a tag, so no need to add it here)

    Example:
    ```properties
    displayName=Flatscape
    compatibleVersion=1.4.7
    author=melky
    tags=simple,modern,smooth
    ```
    </details>
2. Make an `icon.png` file (dimensions are 224x147) in root folder. Please make the icon representative of what the pack would look like.
3. Make a `README.md` file in root folder (this file uses Markdown format to display text, the file will be visible when people click the (?) on your pack). **This file should contain more in-depth information about your pack and some larger sized screenshots of your pack.**
    <details>
        <summary> README.md </summary>

    - If you don't know what to put in your README, copy and paste the following template into a text editor like Notepad or VS Code and fill it with your information and screenshots.

    Template:
    ```README
    # Name of pack (by your name here)

    ![icon](paste link to icon.png here)

    Theme description goes here.

    ## Resizeable mode
    ![ResizeableMode](paste link to resizablemode.png screenshot here)

    ## Fixed mode
    ![FixedMode](paste link to fixedmode.png screenshot here)

    ## Credits
    List out the people and or packs you used to make your pack. 
    You can delete this section if you can safely say your pack is completely original work or if your pack is a recolor of Jagex's UI.
    ```
    </details>     
> ⚠️ If you edited a pack that was already uploaded to the hub, double check if your pack satisfies the prerequisites and then delete the related github files that may have been included when you downloaded the source pack.

4. Fork the [melkypie/resource-packs](https://github.com/melkypie/resource-packs) project, **make sure you UNTICK** "Copy the `master` branch only". 
    <details>
        <summary>How to fork the project</summary>
        i. Click the fork button on the melkypie/resource-packs project page. 
        <p align="center">
        <img width="500" src="https://i.imgur.com/azNgD3K.png">
        </p>
        ii. Untick "Copy the `master` branch only". This step is important so you can add your branch based off of the pack-empty branch. If you only copy the master branch, your pull request will be not merge-able.
        <p align="center">
        <img height="500" src="https://i.imgur.com/9VCir9r.png">
        </p>
    </details>

5. In GitHub Desktop (make sure you're logged in), clone your fork locally. This will create a local path in your File Explorer (if you have never used GitHub Desktop, it will create a folder in Documents, but you can specify the path to any empty folder).
    <details>
        <summary>How to locally clone your fork</summary>
	    i. File -> Clone repository -> select your resource-packs repository -> Clone
               <p align="center"> 
               <img height="500" src="https://i.imgur.com/1e5NwqO.png">
               </p>
	    ii. When you are asked "How are you planning to use this fork?", select the first option: "To contribute to the parent project" and click continue.
    </details>
        
6. Make your new pack's branch, where the new branch name must be in the format of `pack-<your-packs-name>` and must be unique from all the other hub packs.
	1. In the top left switch the "Current branch" to `pack-empty`. 
        <img src="https://i.imgur.com/dMoIzAH.gif">
	2. Create a new branch (Branch -> New branch...) and then create the branch based on `pack-empty` and name the branch in the format of `pack-<your-packs-name>` (e.g. `pack-dark-vanilla`)
        <p align="left"> 
        <img src="https://i.imgur.com/bO2LfAx.png">
        </p>
7. Click the "Show in Explorer" button in the main window, to see the directory where you cloned your fork. 
        <p align="left"> <img height="500" src="https://i.imgur.com/jj4EdEy.gif"> </p>
8. Copy all your pack's files (sprite folders and all the other stuff), and paste it to the directory where you cloned your fork.
        <p align="left"> <img height="500" src="https://i.imgur.com/W9WgZmD.gif"> </p>
9. Make a commit (bottom left, for your first commit you can just write "added `<your pack's name>`"). Double check to see if everything is selected for your first commit. 
        <p align="left"> <img height="500" src="https://i.imgur.com/f8xTPLs.png"> </p>
10. Click "Publish branch" (or "Push origin") to upload the pack to your fork, and you will be prompted to create a pull request. Click "Create Pull Request" and your web browser will open a page comparing across forks.
11. Select the `head repository` as your own fork and the `compare` as your pack's branch in your fork
12. Select the `base repository` as `melkypie/resource-packs` and the `base` as `pack-empty` branch (We will create a new branch for you in the main repository after you submit your pull request and edit it in) 
        <p align="left"> <img src="https://i.imgur.com/nZlcPjA.gif"> </p>
13. Write in any desired comments. When done, click on the green `Create pull request` again.
14. Now you wait until we review your pack.