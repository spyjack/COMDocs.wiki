# LevelGenerator.cs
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

`public` CreateNewLevelData(`GenerationDefinition` __genData_,`LevelDifficultyData` __difficulty_):
 > Starts `CreateNewLevelDataRoutine` coroutine using __genData_ and __difficulty_ as input

`public`, `Vector2int` PercentToWorldCoords(`Vector2` __percentCoords_,`LevelData` __level_):
 > Returns `Vector2int` rounded position of the level based on the percentage of the level used as the X and Y coordinates of __percentCoords_

`public`, `string` DebugLevelToPrint(`LevelData` __lvl_):
 > Prints base layer of tiles and object layer in a grid of text using the tile or objects ID

`IEnumerator` CreateNewLevelDataRoutine(`GenerationDefinition` __genData_,`LevelDifficultyData` __difficulty_):
 > Begins level generation process, turning _levelIsGenerating_ to true until finished. Activates `GenerateFields`, `GenerateWaterSystemsData`, `GenerateRoadData`, `GenerateVegetation`, `GenerateSceneryChunks`, `GeneratePresetSceneryChunks`, and `GenerateObjectiveSceneryChunks` in that order.

`LevelData` SetUpLevelData(`GenerationDefinition` __genData_,`LevelDifficultyData` __difficulty_):
 > 


