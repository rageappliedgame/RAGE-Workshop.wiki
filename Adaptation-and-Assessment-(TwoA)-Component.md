#### Table of content
[Introduction](#introduction)  
--- [Purpose](#purpose)  
--- [Assumed game structure](#gamestructure)  
--- [Difficulty rating](#difficultyrating)  
--- [Skill rating](#skillrating)  
--- [Player's performance metrics](#performancemetrics)  
--- [Use cases of TwoA](#usecases)  
[Downloading the library](#download)  
--- [Manual download](#manualdownload)  
[Adding the library to the JCSG_Puzzle game project](#integrate)  
[Referencing to the library within the JCSG_Puzzle game project](#referencegame)  
[Referencing to the RAGE Client-side architecture within the TwoA project](#referencerage)  

# Introduction <a name="introduction"/>
## Purpose <a name="purpose"/>
The Adaptation and Assessment (TwoA) component provides two main functionalities:
* assessment of the player’s skill and game difficulty
* adaptation of the game difficulty to player’s skill
Both assessment and adaptation are done in real time, automatically, and stealthy without interrupting the gameplay. The assessment of the player’s skill can be used to track the player’s learning progress and for the adaptation of difficulty. The difficulty adaptation is pedagogically beneficial by keeping the player motivated and providing smoother learning experience.

The TwoA component works in a manner similar to matchmaking algorithms such as Elo and TrueSkill. However, instead of matching two human players, the TwoA component tries to match a human player to a game content with difficulty level that matches the player’s skill level. Both player skill and game difficulty are represented with numerical ratings.

## Assumed game structure <a name="gamestructure"/>
It is assumed that a game consists of one or more individually playable scenarios. Scenarios can be played sequentially without any strict order, and the player can play one scenario at the time. The same scenario can be replayed by the same player one or more times. It is further assumed that scenarios vary in difficulty and demand different levels of skills from the player. Finally, it is assumed that a scenario has a learning content.

## Difficulty rating <a name="difficultyrating"/>
Each scenario will have a quantitative difficulty rating in the TwoA component. A higher rating will indicate higher difficulty that may demand higher skills from a player.

## Skill rating <a name="skillrating"/>
A player will also have a quantitative skill rating in the TwoA component. A higher rating of a player will indicate higher skill. Player's skill rating can be updated after each scenario played by the player. If the player underperforms in a scenario then player's rating will decrease and increase otherwise. Player's skill rating will be estimated based on player's performance metrics. If the option for dynamic ratings for scenarios is enabled then difficulty ratings of a scenario will be recalculated after each playthrough. If the player underperforms in a scenario then scenario's rating will be increased. Scenario's rating will be decreased if the player performs better than expected.
1. A new player will be assigned a rating close to 0. The TwoA component will automatically re-estimate this skill rating after each scenario played by the player.
2. Assigning quantitative difficulty ratings to scenarios can be done by one of following ways:
* Assign initial random ratings (e.g. 0) to scenarios and let the TwoA component to adaptively estimate real difficulty ratings during gameplays with real players.
* Assign initial random ratings to scenarios and let the TwoA component to adaptively estimate real difficulty ratings during a pre-test experiment with the human participant.
* Ratings are assigned by an experienced teacher (expert).
3. Setting difficulty ratings for scenarios to be either fixed or dynamic:
* Once set for scenarios, fixed ratings will not change (will not be re-estimated by the TwoA component). This option is helpful if difficulty ratings of scenarios are well known and not expected to change.
* If ratings are dynamic then scenario's rating will be re-estimated after playthrough based on player's performance metrics. This option is helpful if scenario’s difficulty is not known clearly. The TwoA component will be able to estimate scenario's true difficulty rating after several playthroughs.

## Player's performance metrics <a name="performancemetrics"/>
Performance metrics indicate how well a player performed within a game scenario. The TwoA component can accept one of two following performance metrics:
* A combination of response time and accuracy
* Accuracy only

_A combination of response time and accuracy_: Response time is an amount of time a player required to finish the scenario. The value of accuracy is 1 if the player was able to finish a scenario successfully and 0 otherwise. There are can be various ways to measure the accuracy: 
* overall outcome of all activities within a scenario are evaluated as 0 or 1; 
* not being able to finish the game within certain time threshold; 
* making more than a certain number of errors; 
* making more than a certain number of suboptimal decisions; etc.

_Accuracy only_: Accuracy can be any value between 0 and 1. For example, a value of 1 indicates a complete victory while 0 indicates a complete loss. A value of 0.5 can be used to indicate a draw.

The puzzle game used in the hands-on session of the workshop requires a combination of response time and accuracy.

## Use cases of TwoA <a name="usecases"/>
1. The TwoA asset will track learning rate of students using a non-intrusive assessment based on player's performance metrics (for details see Appendix 1).
2. The TwoA asset can be used to identify possible learning content gaps in scenarios (for details see Appendix 2).
3. The TwoA asset will recommend a next scenario most suitable to the current skill level of the player.

# Downloading the library <a name="download"/>
## Manual download <a name="manualdownload"/>
The TwoA component can be downloaded at [Github repository](https://github.com/rageappliedgame/HatAsset).
1. Open the [Github repository](https://github.com/rageappliedgame/HatAsset).
2. Click the "_Clone or download_" button in the top-right corner.
3. Select the option “_Download ZIP_” and download the zip file. The downloaded zip file should be named something like “_HatAsset-1.2.5-noXML.zip_”.
4. Extract the content of the zip file.

The extracted “_HatAsset-1.2.5-noXML_” folder should contain multiple subfolders explained below:
* _TwoA_ – contains raw source code for the TwoA asset. The source code is packaged as a Visual Studio project.
* _TwoA_Portable_ – contains the portable version of TwoA’s Visual Studio project. We will not use it in this tutorial.
* _binary_ – contains binary version of the TwoA asset compiled as DLL file: “_TwoA.dll_”. The folder also contains another file “_RageAssetManager.dll_”.
* _TestApp_ – contains a simple dummy project demonstrating the use of the TwoA asset such as instantiation and calls to its API. We will ignore this dummy project in this tutorial and going to create a new one from scratch.
* _manual_ – contains documentation for the TwoA asset. The “_TwoA-DesignDocument-v1.2.5_” provides a technical description of the API. The “_TwoA-UseCaseDocument-v1.2_” provides descriptions of cases of how the asset can be used in games. Some of these cases will be also discussed in this document.

# Adding the library to the JCSG_Puzzle game project <a name="integrate"/>
If you have manually downloaded the library then it needs to be imported to the "_JCSG_Puzzle_" solution. Follow steps below:
1. A right-mouse click on the “_Solution ‘JCSG_Puzzle’_” in the Solution Explorer to bring a pop-up menu.
2. In the popup menu, select “_Add -> Existing Project_”.
3. In the “_Add Existing Project_” dialogue, select following file “_HatAsset-1.2.5-noXML\TwoA\TwoA.csproj_”. Click the _OK_ button if you are prompted with the security warning "_You should only open projects from a trustworthy source_".

# Referencing to the library within the JCSG_Puzzle game project <a name="referencegame"/>
If you have manually downloaded and imported the library then it needs to be referenced within the "JCSG_Puzzle" solution. Follow steps below:
1. In the _Solution Explorer_, expand the "_JCSG_Puzzle_" project and right-mouse click on the “_References_”.
2. In the pop-up menu, select “_Add Reference …_”.
3. In the “_Reference Manager_” dialogue, select “_Projects_” and check the box next to the "_TwoA_" option.
4. Click the _OK_ button.

# Referencing to the RAGE Client-side architecture within the TwoA project <a name="referencerage"/>
1. In the _Solution Explorer_, expand the "_TwoA_" project and right-mouse click on the “_References_”.
2. In the pop-up menu, select “_Add Reference …_”.
3. In the “_Reference Manager_” dialogue, select “_Projects_” and check the box next to the "_RageAssetManager_" option.
4. Click the _OK_ button.