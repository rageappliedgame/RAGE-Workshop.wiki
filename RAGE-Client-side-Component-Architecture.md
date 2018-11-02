#### Table of content
[Purpose](#purpose)  
[Downloading the library](#download)  
--- [Manual download](#manualdownload)  
[Adding the library to the JCSG_Puzzle game project](#integrate)  
[Referencing to the library within the JCSG_Puzzle game project](#referencegame)  

# Purpose <a name="purpose"/>
The RAGE Client-side Architecture acts as a light-weight middleware architecture between a game engine and the RAGE-compliant components.
* It offers a standardized interface for connecting RAGE-compliant components to a game engine.
* It provides a centralized implementation of a set of functionalities that are commonly used by RAGE-compliant components.
* It discourages from including a platform-specific code in a component implementation.
* It discourages the RAGE-compliant components from having code that may interfere with the game code.

# Downloading the library <a name="download"/>
## Manual download <a name="manualdownload"/>
The latest version of the RAGE client-side asset architecture (RAGE architecture for short) can be downloaded at [RAGE Github repository](https://github.com/rageappliedgame/AssetManager).
1. Open the [Github repository](https://github.com/rageappliedgame/AssetManager).
2. Click the "_Clone or download_" button in the top-right corner.
3. Select the option “_Download ZIP_” and download the zip file. The downloaded zip file should be named something like “_AssetManager-master.zip_”.
4. Extract the content of the zip file.
We are mainly interested in the content of the “_RageAssetManager_” subfolder. Its path should resemble: “_\AssetManager-master\RageAssetManager_”. The “_RageAssetManager_” folder contains a raw source code for the RAGE architecture. The source code is packaged as a Visual Studio project and can be easily integrated into another project.

# Adding the library to the JCSG_Puzzle game project <a name="integrate"/>
If you have manually downloaded the library then it needs to be imported to the "_JCSG_Puzzle_" solution. Follow steps below:
1. A right-mouse click on the “_Solution ‘JCSG_Puzzle’_” in the Solution Explorer to bring a pop-up menu.
2. In the popup menu, select “_Add -> Existing Project_”.
3. In the “_Add Existing Project_” dialogue, select following file “_AssetManager-master\RageAssetManager\RageAssetManager.csproj_”. Click the _OK_ button if you are prompted with the security warning "_You should only open projects from a trustworthy source_".

# Referencing to the library within the JCSG_Puzzle game project <a name="referencegame"/>
If you have manually downloaded and imported the library then it needs to be referenced within the "JCSG_Puzzle" solution. Follow steps below:
1. In the _Solution Explorer_, expand the "_JCSG_Puzzle_" project and right-mouse click on the “_References_”.
2. In the pop-up menu, select “_Add Reference …_”.
3. In the “_Reference Manager_” dialogue, select “_Projects_” and check the box next to the "_RageAssetManager_" option.
4. Click the _OK_ button.