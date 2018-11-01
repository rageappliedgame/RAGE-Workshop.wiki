#### Table of content
[Setting up](#settingup)  
[Enabling TwoA](#enabletwoa)  
--- [Step 1](#step1)  
--- [Step 2](#step2)  
--- [Step 3](#step3)  
--- [Step 4](#step4)  
--- [Step 5](#step5)  


# Setting up. <a name="settingup"/>  
Before starting the coding session, make sure you have performed the following steps:
1. Make sure you have Visual Studio installed and ready to use (Install '.NET desktop development' and choose the 'Visual C#' environment at first startup).
2. [Familiarize yourself with the Puzzle Game mechanics](https://github.com/rageappliedgame/RAGE-Workshop/wiki/The-Puzzle-Game).
3. [Download the game project](https://github.com/rageappliedgame/RAGE-Workshop/raw/master/JCSG_Puzzle.zip).
4. Try running the game at its current state (which is without TwoA's functionality) by pressing the Start button ![startbtn](http://bcogs.net/RAGEworkshop/startBtn.jpg).
5. [Add the RAGE client-side component architecture library into the game.](https://github.com/rageappliedgame/RAGE-Workshop/wiki/RAGE-Client-side-Component-Architecture)
6. [Add the TwoA component library into the game.](https://github.com/rageappliedgame/RAGE-Workshop/wiki/Adaptation-and-Assessment-(TwoA)-Component)


# Enabling TwoA. <a name="enabletwoa"/>  
By default, the game does not yet make use of TwoA's functionality. In this hands-on session, you will enable TwoA's functionality in steps by uncommenting the five `define` macros below which then enable pieces of code the game uses to interact with TwoA.
```
//! Integrate and Setting up TwoA.
//!  1) In Form_Load (at program startup) we Setup TwoA:
//!   a) We add a scenario for each puzzle level with a default difficulty of 1.
//!   b) We add a single player with a default skill of 1.1.
//!   c) Uncomment the #define STEP1 line in Bridge.cs as well. 
//#define STEP1

//! Using TwoA.
//!  1) In order to use TwoA we:
//!   a) Use TwoA to select a next suitable scenario.
//!   b) After completion of a Puzzle we ask TwoA to update it's scenario ratings and player skills. 
//#define STEP2

//! Visualization in Chart.
//!  1) To Visualize TwoA's changes to scenario ratings and player skills we visualize them in a bar chart.
//!   a) Bars represent scenarios, 
//!   b) The horizontal marker is the player's skill.
//!   c) The vertical marker is the level being (or just) played. 
//!   d) The current scenario bar is red if it became more difficult and green if it became easier.
//!   e) The Bar's tooltip show the current level info.
//#define STEP3

//! Saving TwoA Data after level completion.
//!  1) Data is stored in Xml Format.
//!   a) Scenario Data.
//!   b) Player Data.
//!   c) Historical Data on Game Play.
//!   d) Uncomment the #define STEP4 line in Bridge.cs as well.
//#define STEP4

//! Loading TwoA Data at startup.
//!  1) Data is loaded from Xml Format (if file is present).
//!   a) Scenario Data.
//!   b) Player Data.
//!   c) Historical Data on Game Play.
//#define STEP5
```

## Step 1 <a name="step1"/>  
In the following code, uncomment the last line `#define STEP1` by deleting `//` at the front.  
```
//! Integrate and Setting up TwoA.
//!  1) In Form_Load (at program startup) we Setup TwoA:
//!   a) We add a scenario for each puzzle level with a default difficulty of 1.
//!   b) We add a single player with a default skill of 1.1.
//!   c) Uncomment the #define STEP1 line in Bridge.cs as well.
//#define STEP1
```

This step enables the following pieces of game code that initializes TwoA and connects it with the game.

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

## Step 2 <a name="step2"/>  
In the following code, uncomment the last line `#define STEP2`.  
```
//! Using TwoA.
//!  1) In order to use TwoA we:
//!   a) Use TwoA to select a next suitable scenario.
//!   b) After completion of a Puzzle we ask TwoA to update it's scenario ratings and player skills.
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
In the following code, uncomment the last line `#define STEP3`.  
```
//! Visualization in Chart.
//!  1) To Visualize TwoA's changes to scenario ratings and player skills we visualize them in a bar chart.
//!   a) Bars represent scenarios,
//!   b) The horizontal marker is the player's skill.
//!   c) The vertical marker is the level being (or just) played.
//!   d) The current scenario bar is red if it became more difficult and green if it became easier.
//!   e) The Bar's tooltip show the current level info.
//#define STEP3
```

This step enables real-time visualization of TwoA ratings in the game UI. This code uses TwoA API for accessing scenario data:  
`List<ScenarioNode> scenarios = twoA.AllScenarios(adaptID, gameID).OrderBy(p => p.ScenarioID).ToList();`  
However, TwoA does not provide any visualization functionality, and, therefore, it is implemented in the ingame code.

## Step 4 <a name="step4"/>  
In the following code, uncomment the last line `#define STEP4`.  
```
//! Saving TwoA Data after level completion.
//!  1) Data is stored in Xml Format.
//!   a) Scenario Data.
//!   b) Player Data.
//!   c) Historical Data on Game Play.
//!   d) Uncomment the #define STEP4 line in Bridge.cs as well.
//#define STEP4
```

This step enables storing of TwoA data in an XML data.  

Individual player's data is stored in an instance of TwoA's public class `PlayerNode`. All player data is automatically serialized from this data structure:  
`XmlSerializer PlayerDataSerializer = new XmlSerializer(typeof(List<PlayerNode>));`  

Similarly, level data is stored in an instance of `ScenarioNode` class, which is also automatically serialized:  
`XmlSerializer ScenarioDataSerializer = new XmlSerializer(typeof(List<ScenarioNode>));`  

Finally, a record of every gameplay is stored in an instance of `Gameplay` class. It is also stored so that learning analytics can be performed on it:  
`XmlSerializer GamePlayDataSerializer = new XmlSerializer(typeof(List<Gameplay>));`

## Step 5 <a name="step5"/>  
In the following code, uncomment the last line `#define STEP5`.  
```
//! Loading TwoA Data at startup.
//!  1) Data is loaded from Xml Format (if file is present).
//!   a) Scenario Data.
//!   b) Player Data.
//!   c) Historical Data on Game Play.
//#define STEP5
```

This step enables automatically loading (deserializing) previously stored TwoA's player, level, and gameplay data.