# [LevelGenerator.cs](https://github.com/spyjack/COMDocs/blob/main/LevelGenerator.cs)
Public Class LevelGenerator

Inherits : [MonoBehavior](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)
***
### Variables

LevelGenInstance - _`levelGenerator`_

defaultGenData - _`GenerationDefiniton`_

generatedLevel - _`Transform`_

lvl - _`LevelData`_

activePathMakers - _`List<PathMaker>`_

pathsMade - _`int`_

activeWaterSystems - _`List<WaterSystem>`_

waterSystemsMade - _`int`_

levelIsGenerating - _`bool`_

waterGenerating - _`bool`_

pathGenerating - _`bool`_

debugDisplay - _`Text`_

presetLoader - _`PresetLoader`_

transitioner - _`LevelTransitioner`_

***
### Properties

Generator - `Get` - Returns active static instance of _LevelGenInstance_

Level - `Get` - Returns current values of _lvl_

IsGenerating - `Get` - Returns `bool` of _levelIsGenerating_

***
### Functions

`public` **CreateNewLevelData**(`GenerationDefinition` __genData_,`LevelDifficultyData` __difficulty_):
 > Starts `CreateNewLevelDataRoutine` coroutine using __genData_ and __difficulty_ as input

`public`, `Vector2int` **PercentToWorldCoords**(`Vector2` __percentCoords_,`LevelData` __level_):
 > Returns `Vector2int` rounded position of the level based on the percentage of the level used as the X and Y coordinates of __percentCoords_

`public`, `string` **DebugLevelToPrint**(`LevelData` __lvl_):
 > Prints base layer of tiles and object layer in a grid of text using the tile or objects ID

`IEnumerator` **CreateNewLevelDataRoutine**(`GenerationDefinition` __genData_,`LevelDifficultyData` __difficulty_):
 > Begins level generation process, turning _levelIsGenerating_ to true until finished. Activates `GenerateFields`, `GenerateWaterSystemsData`, `GenerateRoadData`, `GenerateVegetation`, `GenerateSceneryChunks`, `GeneratePresetSceneryChunks`, and `GenerateObjectiveSceneryChunks` in that order.

`IEnumerator` **DoWaterFlowUpdate**(`WaterSystem` __waterSystem_,`LevelData` __level_):
 > Triggers `WaterSystem.DoWaterFlow()` for every active water system until all water systems have been generated

`IEnumerator` **DoPathWalking**(`GenerationDefinition` __genData_,`LevelData` __level_):
 > Makes all active `PathMaker` instances walk, which causes roads to be generated using the drunken walker algorithm

`LevelData` **SetUpLevelData**(`GenerationDefinition` __genData_,`LevelDifficultyData` __difficulty_):
 > Returns new `LevelData`, which is used to store all of a generated levels data

**GenerateFields**(`GenerationDefinition` __genData_,`LevelData` __level_):
 > Loops through all defined fields in the __genData_ and adds them to the __level_

**GenerateWaterSystemsData**(`GenerationDefinition` __genData_,`LevelData` __level_):
 > Loops through __genData_.`GetWaterSystems(__level_)` and queues them for generation

**GenerateRoadData**(`GenerationDefinition` __genData_,`LevelData` __level_):
 > Defines the main path starting point and data for the `PathMaker`, then starts the `DoPathWalking` coroutine

**GenerateVegetation**(`GenerationDefinition` __genData_,`LevelData` __level_):
 > Loops through the __level_ and defines vegetation placement on the object layer using perlin noise and tile filters

**GenerateSceneryChunks**(`GenerationDefinition` __genData_,`LevelData` __level_):
 > Currently does nothing, will generate random scenery chunks from a pool of available options.

**GeneratePresetSceneryChunks**(`GenerationDefinition` __genData_,`LevelData` __level_):
 > For each defined `POISpecification`s, places inside the borders based on the preset chance.

**GenerateObjectiveSceneryChunks**(`GenerationDefinition` __genData_,`LevelData` __level_):
 > For each defined `ObjectiveLayout`, places the prefab inside the level randomly.

**GenerateSceneryGrid**(`LevelData` __level_,`Vector2Int` __offset_, SceneryChunk __scenery_,):
 > goes through each tile in the chunk and sets the tile value if not null as well as the object.
