## Project
* Corresponds to, at the least, a `.spec` file and a `configs/` subfolder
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

Folder structure:

* `lib/handlers`
    * `robot1`
    * `robot2`
    * `shared`
        * `pose`
        * `motionControl`
        * ...

Classes and subclasses:

* Handler
  
  All following handlers are a subclass of the Handler object, which takes a reference of the LTLMoPExecutor object when instantiated. 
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
Defined in hsubConfigObjects.py to keep things separated.

Each has `__str__()` function for saving to file (except maybe multiline ones?)

Hierarchy (generally, top to bottom):
* ExperimentConfig
    * Information necessary to run in a specific experimental setup
    * Corresponds to a `.config` file in the `configs/` subdirectory of a Project
    * Contains:
        * One or more RobotConfigs
        * Path to `.config` file, or `None`
        * Mapping from proposition names to collection (Boolean formula?) of HandlerConfigs

* RobotConfig
    * Information about a robot involved in the experiment
    * Contains:
        * Robot name
        * Robot type
        * One or more HandlerConfigs

* HandlerConfig
    * Three possible states (no need to explicitly track; evident from storage location)
        1. Load from handler module, fill with defaults from comments (`hsub.handlerConfigs[robot_type][handler_type]` where `handler_type` is a handler class and `robot_type` is a robot type (string) or `"shared"`).  Warn if type does not match folder name, but don't halt.
        2. Override method params with any defaults from `.robot` file (`hsub.robotConfigs[robot_type].handlerConfigs[handler_type]`)
        3. Override method params with any defaults from `.config` (`hsub.experimentConfigs[exp_cfg_name].robots[robot_name].handlerConfigs[handler_type]`)
    * Contains one or more ParametrizedHandlerMethods
    * If initialized for execution, contains reference to instantiated Handler object

* HandlerMethodConfig
    * Contains one or more HandlerMethodParameters
    * initialize()
    * If initialized for execution, contains reference to function object and exports a call(value) function

* MethodParameterConfig
    * An argument to a handler method
    * Contains name, description, type, value, and default as determined by performing introspection on the individual handler modules

* HandlerSubsystem
    * Input: proj (for config file path, prop names, map, etc.) 
    * Main Method: construct compiled runtimeStr for each handler, instantiate all handlers, string2Method for configEditor(?)
    * prop_mapping maps from prop names to ParametrizedHandlerMethod
    * Public methods:
        * setExecutionContext(executor_obj)
        * initializeHandlers()
        * getSensorValue(sensor_name)
        * setActuatorValue(actuator_name)
        * doMotion(destination_region, robot_name=None)
        * onProjUpdated()
        * onMapUpdated()
        * getHandlerObject("handler_type")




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