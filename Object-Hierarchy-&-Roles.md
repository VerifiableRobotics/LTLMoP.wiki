Project: 
* specification 
* map (and mapping from decomposed regions to original)
* settings (proposition names, current configuration, compilation settings)

HandlerSubsystem:
* load info about handlers (class introspection)
* load and write simulation config files
* instantiate handlers
* mediate calls to handlers during execution

Executor:
* connect discrete FSA controller with continuous handler controllers to create hybrid controller
* optionally act as server that can be connected to via GUI, etc.

SpecCompiler:
* pass specification through parser
* export LTL files
* call synthesis algorithm, parse output

FSA:
* store discrete strategy