# Existing Examples

Here is a list of robot task examples for LTLMoP. All examples are located in the `src/examples` folder.

## Spider
### Robot task explanation
For this task the Spider robot will walk across the field and go scare the Nao robot. The spider robot will start under a box and will start to move once the box is removed. The spider will utilize different walking gaits based on the terrain it is currently working through. Once the spider robot get into the region where the Nao robot locates, the spider robot will perform predefined actions. The Nao robot will react in response.
### Features demonstrated in this example
* Different walking gaits of the spider robot to allow it pass through more complex terrains.
* The ability to utilize sensing and actuation from multiple robots simultaneously.


## firefighting
### Robot task explanation
For this task, the robot acts as a firefighter in a simple household environment. The mission of the robot is to search the whole house, and bring any detected hazardous item to the porch region. In addition, if the robot detects a person, it needs to stay in place and radio for help.
### Features demonstrated in this example
* The ability to specify picking up, carrying and dropping an item
* The ability to refer to multiple regions with a group name and quantifiers. 






