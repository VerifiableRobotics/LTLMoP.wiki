## <center>Overview</center>
The specification editor (specEditor.py) is where the user specifies a mission for the robot, by dictating tasks in one of the supported languages. It consists of three windows, as shown below and explained in detail in the remainder of this page, as well as a menu bar:
<center>![specEditor Overview](https://dl.dropboxusercontent.com/u/43993203/Github%20Wiki/overview.png)</center>
* Main window: This is where the user actually types in the specification tasks (components of the robot's mission)
* Right window: Regions - Sensors - Actuators - Custom Propositions
* Bottom window: Compiler Log - LTL Output - Workspace Decomposition
* Menu bar: File - Edit - Run - Debug

For detailed instructions on how to create a map, write a specification, and run (simulate) the mission, please see the [tutorial](Tutorial).

### <center>Main window</center>

...

Insert a `#` at the beginning of a line to comment it out. The line's text will turn green.

<center>![Main (specification) window](https://dl.dropboxusercontent.com/u/43993203/Github%20Wiki/spec.png)</center>

#### Supported Language Pipelines
The user can choose to write [task specifications](Task Specifications) in any of the following languages:
* [Structured English](https://github.com/LTLMoP/LTLMoP/wiki/Structured%20English%20Parser) (`default`)
* A small subset of natural language via [SLURP](https://github.com/LTLMoP/LTLMoP/wiki/SLURP) (Situation and Language Understanding Robot Platform)
* [Raw LTL](https://github.com/LTLMoP/LTLMoP/wiki/Raw%20LTL%20Specification%20Parser) (the GR(1) fragment of Linear Temporal Logic)

The choice is made in the Parser mode menu, as shown below:
<center>![Parser mode](https://dl.dropboxusercontent.com/u/43993203/Github%20Wiki/parser.png)</center>

### <center>Right window</center>
#### Regions
<center>![Regions](https://dl.dropboxusercontent.com/u/43993203/Github%20Wiki/regions.png)</center>

#### Sensors
<center>![Sensors](https://dl.dropboxusercontent.com/u/43993203/Github%20Wiki/sensors.png)</center>

#### Actuators
<center>![Actuators](https://dl.dropboxusercontent.com/u/43993203/Github%20Wiki/actuators.png)</center>

#### Custom Propositions
Same as actuators.

### <center>Bottom window</center>
#### Compiler Log
<center>![Compiler Log](https://dl.dropboxusercontent.com/u/43993203/Github%20Wiki/compiler.png)</center>

#### LTL Output
<center>![LTL Output](https://dl.dropboxusercontent.com/u/43993203/Github%20Wiki/LTL.png)</center>

#### Workspace Decomposition
<center>![Workspace Decomposition](https://dl.dropboxusercontent.com/u/43993203/Github%20Wiki/decomposition.png)</center>

### <center>Menu bar</center>
#### File
<center>![File menu](https://dl.dropboxusercontent.com/u/43993203/Github%20Wiki/file.png)</center>

#### Edit
<center>![Edit menu](https://dl.dropboxusercontent.com/u/43993203/Github%20Wiki/edit.png)</center>

#### Run
<center>![Run menu](https://dl.dropboxusercontent.com/u/43993203/Github%20Wiki/run.png)</center>

#### Debug
<center>![Debug menu](https://dl.dropboxusercontent.com/u/43993203/Github%20Wiki/debug.png)</center>