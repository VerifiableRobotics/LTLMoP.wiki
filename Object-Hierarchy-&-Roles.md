Project: 
* specification 
* map (and mapping from decomposed regions to original)
* settings (proposition names, current configuration, compilation settings)

HandlerSubsystem:
* load info about handlers (class introspection)
* load and write simulation config files
* instantiate handlers
* mediate calls to handlers during execution

    Detailed description

    * Objects
        1. ParameterObject
        1. MethodObject
            * toString function for saving
        1. HandlerObject
            * toString function for saving
        1. RobotObject
            * toString function for saving
        1. ConfigObject
            * toString function for saving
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




Executor:
* connect discrete FSA controller with continuous handler controllers to create hybrid controller
* optionally act as server that can be connected to via GUI, etc.

SpecCompiler:
* pass specification through parser
* export LTL files
* call synthesis algorithm, parse output

FSA:
* store discrete strategy