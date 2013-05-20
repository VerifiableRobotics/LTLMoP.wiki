## Applications

### Unknown-Region Exploration
* Trigger: handler (upon detection of a new region that would affect the strategy)
* Changes: map, specification (group update)

### Dialogue-based Control
* Trigger: UI (upon "go" command)
* Changes: specification

### Runtime Verification/Robustness
* Trigger:
* Changes:

### Online Trajectory Optimization (?)
* Trigger: Current environment input is not in a list/dict (simple) Current goal order changed from previous ones (advance)
* Changes:spec (ltl file)

## Approach

1. pause execution
2. modify existing specification as appropriate for specific application
3. send through parser
4. remove all initial conditions, replace with current execution state (NOTE: region needs to be specified in terms of new map, and internal propositions need to be limited to only those present in the updated specification)
5. call synthesis (TODO: incremental/patching? what to do if unreal?)
6. load in new strategy
7. alert handlers that project has changed
8. resume execution