#### Table of content
[Setting up](#settingup)  
[Enabling TwoA](#enabletwoa)  
--- [Step 1](#step1)  
--- [Step 2](#step2)  
--- [Step 3](#step3)  


# Setting up. <a name="settingup"/>  
Before starting the coding session, make sure you have performed the following steps:
1. Make sure you have Visual Studio installed and ready to use (Install '.NET desktop development' and choose the 'Visual C#' environment at first startup).
2. [Download, run, and familiarize yourself with the Puzzle Game](https://github.com/rageappliedgame/RAGE-Workshop/wiki/The-Puzzle-Game).
3. [Add the RAGE client-side component architecture library into the game.](https://github.com/rageappliedgame/RAGE-Workshop/wiki/RAGE-Client-side-Component-Architecture)
4. [Add the TwoA component library into the game.](https://github.com/rageappliedgame/RAGE-Workshop/wiki/Adaptation-and-Assessment-(TwoA)-Component)


# Enabling TwoA. <a name="enabletwoa"/>  
By default, the game does not yet make use of TwoA's functionality. In this hands-on session, you will enable TwoA's functionality in steps by uncommenting the five `define` macros below which then enable pieces of code the game uses to interact with TwoA.  
The `define` macros are located inside the _Form1.cs_ file. To open this file, select _Form1.cs_ in the _Solution Explorer_ (tree menu on the right) and press _F7_ (or right-click on _Form1.cs_ to open a pop-up menu and select the _View Code_ option).


## Step 1 <a name="step1"/>  
This step enables the chunks of game code that initializes TwoA and connects it with the game.  

In _Form1.cs_, uncomment the line `#define STEP1` by deleting `//` at the front.
```
//! Integrate and Setting up TwoA.
//!  1) In Form_Load (at program startup) we Setup TwoA:
//!   a) We add a scenario for each puzzle level with a default difficulty of 1.
//!   b) We add a single player with a default skill of 1.1.
//!   c) Uncomment the #define STEP1 line in Bridge.cs as well.
//#define STEP1
```

In _Bridge.cs_, also uncomment the line `#define STEP1` by deleting `//` at the front.
```
//! Enabled the Bridge.
//! Enabled the ILog interface implementation.
// 
//#define STEP1
```

The following chunks of code are enabled in _Form1.cs_.

Define the TwoA's namespace.  
`using TwoANS;`  

TwoA provides two different modes of assessment and adaptation each with a unique ID. Here, we define what mode we want use.  
`String adaptID = DifficultyAdapter.Type;`  

TwoA can be used with different games and different players. Games and players are identified with unique ID within TwoA.  
`String gameID = "Puzzle";`  
`String playerID = "Noob";`  

We create an instance of TwoA class. This instance provides access to all of TwoA's API.  
`TwoA twoA = new TwoA(new Bridge());`  

Here we are adding level data to TwoA. Let TwoA know that there are six levels with the level number serving as level id. Each level is assigned the starting difficulty rating of 1.0 and should be solved by a player within 10 000 milliseconds.
```
foreach (String levelID in Levels.Select(p => p.LevelID).Distinct())
{
    twoA.AddScenario(new ScenarioNode(adaptID, gameID, levelID)
    {
        // starting difficulty rating is 1
        Rating = 1.0,
        // player is given 10 000 milliseconds to solve the puzzle
        TimeLimit = 10 * 1000,
    });
}
```

Here we are adding player information to TwoA. There is one player with a starting rating of 1.1.
```
twoA.AddPlayer(new PlayerNode(adaptID, gameID, playerID)
{
    // [SC] player's starting rating is 1.1
    Rating = 1.1,
});
```

In _Bridge.cs_, the chunks of code below are enabled.  

The bridge defines the `AssetPackage` namespace to use RAGE architecture's functionality.
```
#if STEP1
    using AssetPackage;
    using System.Diagnostics;
```

The Bridge class implements `IBridge` and `ILog` interfaces from the RAGE architecture. The `ILog` interface allows event and error logging for the TwoA component.
```
public class Bridge
#if STEP1
        : IBridge, ILog
#endif
```
```
#if STEP1
    #region ILog

        /// <summary>
        /// Executes the log operation.
        /// 
        /// Implement this in Game Engine Code.
        /// </summary>
        ///
        /// <param name="severity"> The severity. </param>
        /// <param name="msg">      The message. </param>
        public void Log(Severity severity, string msg)
        {
            Debug.WriteLine($"{severity} - {msg}");
        }

    #endregion
#endif
```

## Step 2 <a name="step2"/>  
This step lets the game use TwoA's adaptation and assessment functionalities. Also, this step enables visualization of TwoA's ratings in the game UI.  
In _Form1.cs_, uncomment the last line `#define STEP2`.  
```
//! Using TwoA.
//!  1) In order to use TwoA we:
//!   a) Use TwoA to select a next suitable scenario.
//!   b) After completion of a Puzzle we ask TwoA to update it's scenario ratings and player skills. 
//! Visualization in Chart.
//!  1) To Visualize TwoA's changes to scenario ratings and player skills we visualize them in a bar chart.
//!   a) Bars represent scenarios, 
//!   b) The horizontal marker is the player's skill.
//!   c) The vertical marker is the level being (or just) played. 
//!   d) The current scenario bar is red if it became more difficult and green if it became easier.
//!   e) The Bar's tooltip show the current level info.
//#define STEP2
```

This step enables the following line of code:  
`String nextLevelID = twoA.TargetScenarioID(adaptID, gameID, playerID);`  
This line of code requests TwoA to recommend the level to be played next. Player ID is passed as a parameter. TwoA retrieves the player's rating and chooses a level with a difficulty rating matching the player's rating.

Finally, the following piece of code is called after each puzzle played by a player. This method call to TwoA is used to update the player's skill rating and the level's difficulty rating. `secs` is a time duration the player spent solving the puzzle. `puzzle1.Moves == puzzle1.MyMoves ? 1 : 0` is 1 if the player was able to solve the puzzle with the minimum number of moves and 0 otherwise.

```
Double secs = sw.ElapsedMilliseconds;

twoA.UpdateRatings(adaptID, gameID, playerID, puzzle1.PuzzleID,
                      secs,
                      puzzle1.Moves == puzzle1.MyMoves ? 1 : 0,
                      true,
                      0);
```

## Step 3 <a name="step3"/>  
This step enables the TwoA to store and load player and game data in an XML format via the bridge interface. 

In _Form1.cs_, uncomment the last line `#define STEP3`.  
```
//! Saving TwoA Data after level completion.
//!  1) Data is stored in Xml Format.
//!   a) Scenario Data.
//!   b) Player Data.
//!   c) Historical Data on Game Play.
//!   d) Uncomment the #define STEP3 line in Bridge.cs as well.
//! Loading TwoA Data at startup.
//!  1) Data is loaded from Xml Format (if file is present).
//!   a) Scenario Data.
//!   b) Player Data.
//!   c) Historical Data on Game Play.
//#define STEP3
```

In _Bridge.cs_, uncomment the last line `#define STEP3`.  
```
//! Enabled the IDataStorage interface implementation.
// 
//#define STEP3
```

The chunks of code below are enabled in _Form1.cs_.

Level data, such as ratings, is loaded into TwoA from an _AllScenarios.xml_ XML file:
```
//! (Re)Load Scenario Data
//
twoA.LoadScenarioData();
```

Player data is also loaded into TwoA from an _AllPlayers.xml_ XML file:
```
//! (Re)Load Player Data
//
twoA.LoadPlayerData();
```

Records of puzzles played previously are also loaded:
```
twoA.LoadGamePlayData();
```

Finally, player and level data and gameplay records are saved back to the xml files when the game is being closed:
```
twoA.SavePlayerData();
twoA.SaveScenarioData();
twoA.SaveGamePlayData();
```

In _Bridge.cs_, this step enables a set of methods for managing, reading, and writing files.
```
#if STEP3
    #region IDataStorage

        /// <summary>
        /// Deletes the given fileId.
        /// </summary>
        ///
        /// <param name="fileId"> The file identifier to delete. </param>
        ///
        /// <returns>
        /// true if it succeeds, false if it fails.
        /// </returns>
        public bool Delete(string fileId)
        {
            if (File.Exists(fileId))
            {
                File.Delete(fileId);

                return true;
            }

            return false;
        }

        /// <summary>
        /// Check if exists the file with the given identifier.
        /// </summary>
        ///
        /// <param name="fileId"> The file identifier to delete. </param>
        ///
        /// <returns>
        /// true if it succeeds, false if it fails.
        /// </returns>
        public bool Exists(string fileId)
        {
            return File.Exists(fileId);
        }

        /// <summary>
        /// Gets the files.
        /// </summary>
        ///
        /// <remarks>
        /// A List&lt;String&gt; gave problems when compiled as PCL and added to a Xamarin Forms project
        /// containing iOS, Android and WinPhone subprojects.
        /// </remarks>
        ///
        /// <returns>
        /// An array of filenames.
        /// </returns>
        public string[] Files()
        {
            throw new System.NotImplementedException();
        }

        /// <summary>
        /// Loads the given file.
        /// </summary>
        ///
        /// <param name="fileId"> The file identifier to load. </param>
        ///
        /// <returns>
        /// A String with with the file contents.
        /// </returns>
        public string Load(string fileId)
        {
            return File.Exists(fileId)
                ? File.ReadAllText(fileId)
                : null;
        }

        /// <summary>
        /// Saves the given file.
        /// </summary>
        ///
        /// <param name="fileId">   The file identifier to delete. </param>
        /// <param name="fileData"> Information describing the file. </param>
        public void Save(string fileId, string fileData)
        {
            File.WriteAllText(fileId, fileData);
        }

    #endregion
#endif
```