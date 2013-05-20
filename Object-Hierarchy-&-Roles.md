## Project
* Corresponds to, at the least, a `.spec` file and a `configs` subfolder
* Contains:
    * Specification 
    * Reference to Map (and mapping from decomposed regions to original)
    * Settings:
        * Proposition names
        * Reference to current ExperimentConfig
        * Compilation settings

## Map (formerly RegionFileInterface)
* Corresponds to a `.regions` file
* Can be either "decomposed" or "undecomposed"

## HandlerSubsystem
* Load info about handlers (class introspection)
* Load and write experiment config files
* Instantiate handlers
* Mediate calls to handlers during execution

### Handlers

Classes and subclasses:

* Handler
    * InitHandler: perform any pre-experiment initialization 
    * SensorHandler: handle connection to sensors and abstraction (continuous sensor value -> discretized value over proposition(s))
    * ActuatorHandler: handle connection to actuators and abstraction (discretized actuator value -> continuous action)
    * PoseHandler: handle connection to pose provider and abstraction (continuous pose -> region in discrete workspace)
    * MotionControlHandler: control high-level region-to-region movement (start region, dest. region -> motion)
        * needs to specify whether it depends on lower-level movement handlers or not (or both)
        * needs to provide a `stop()` method to abort any action and stay in place
    * DriveHandler (optional): converts global [v_x, v_y] vector to-- for example-- [v, w]
        * needs to specify what type(s) of command it generates
    * LocomotionCommandHandler (optional): sends motor commands to robot
        * needs to specify what type(s) of command it expects to receive

### Configuration
Each has __str__() function for saving to file (except maybe multiline ones?)

Hierarchy (generally, top to bottom):
* ExperimentConfig
    * Information necessary to run in a specific experimental setup
    * Corresponds to a `.config` file in the `configs` subdirectory of a Project
    * Contains:
        * One or more RobotConfigs
        * Mapping from proposition names to collection (Boolean formula?) of ParametrizedHandlerMethods
* RobotConfig
    * Information about a robot involved in the experiment
    * Contains:
        * Robot name
        * Robot type
        * One or more HandlerConfigs

* HandlerDescriptor
    1. Load from handler module, fill with defaults from comments
    2. Override method params with any defaults from `.robot` file
    3. Override method params with any defaults from `.config`

* MethodDescriptor
* HandlerMethod
    * If initialized for execution, contains reference to instantiated Handler object
* ParametrizedHandlerMethod (subclass of HandlerMethod)
    * Contains one or more HandlerMethodParameters
* HandlerMethodParameter
    * An argument to a handler method
    * Contains name, description, type, value, and default as determined by performing introspection on the individual handler modules



....
* Parsers
    1. HandlerParser
        * Input: handler folder path
        * Main Method: loadHandler(to HandlerObj)
    1. RobotParser
        * Input: handler folder path
        * Main Method: loadRobot (to RobotObj)
    1. ConfigParser
        * Input: handler folder path, config folder path
        * Main Method: loadConfig (to ConfigObj)
* HandlerSubsystem
        * Input: proj? Executor? 
        * Main Method: construct compiled runtimeStr for each handler, instantiate all handlers, string2Method for configEditor(?)




## Executor
* Connect discrete FSA controller with continuous handler controllers to create hybrid controller
* Optionally act as server that can be connected to via GUI, etc.

## SpecCompiler
* Pass specification through parser
* Export LTL files
* Call synthesis algorithm, parse output

## FSA (to be called Strategy)
* Store discrete strategy
* Given a current discretized state and env input, return one or more appropriate next moves (or indicate failure)