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

