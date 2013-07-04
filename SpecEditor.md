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

#### Supported Language Pipelines
The user can choose to write [task specifications](Task Specifications) in any of the following languages:
* [Structured English](https://github.com/LTLMoP/LTLMoP/wiki/Structured%20English%20Parser) (`default`)
* A small subset of natural language via [SLURP](https://github.com/LTLMoP/LTLMoP/wiki/SLURP) (Situation and Language Understanding Robot Platform)
* [Raw LTL](https://github.com/LTLMoP/LTLMoP/wiki/Raw%20LTL%20Specification%20Parser) (the GR(1) fragment of Linear Temporal Logic)

The choice is made in the Compilation Options (?) menu, as shown below:
<center>placeholder</center>

### <center>Right window</center>
#### Regions
#### Sensors
#### Actuators
#### Custom Propositions

### <center>Bottom window</center>
#### Compiler Log
#### LTL Output
#### Workspace Decomposition

### <center>Menu bar</center>
#### File
#### Edit
#### Run
#### Debug