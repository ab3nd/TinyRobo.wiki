There is a planning element to the compiler that needs to [[allocate the tasks|TaskAllocation]] to robots and create a program, which is to say both a plan and a sequence of GCPR rules which implement that plan. 

### Scoping

It may actually be possible to do most tasks with homogeneous programs on the robots, rather than specialization. The potential should still be there, though. 

### Notes on planning

* [AI Planning: Systems and Techniques](https://www.aaai.org/ojs/index.php/aimagazine/article/viewFile/833/751)
    30 year overview of the field.

    Domain independent (general reasoning model, most AI research) vs domain dependent (uses domain-specific heuristics). 

    Paper chronology goes up to ~1990s, STRIPS had a pretty strong lineage, as did HEARSAY-II and REF-ARF

    STRIPS was for robot control, HACKER for program generation

    Transition from initial state of the world to known target state of the world

    Actions/Operator schemata have preconditions and effects on the world. They are a class of possible actions that have parameters that can be set to create particular individual actions. "An action that the planner considers  to  be  directly executable is referred to as a primitive action or, simply, a primitive. ". STRIPS operators look a LOT like GCPR rules. They have a precondition, and a sequence of things to add and remove from the world state when executed. 

    The STRIPS rules look a lot like the generative rules from e.g. Meld too. 

    World states can be traversed by applying rules whose preconditions are met to the current state, leading to a new state. A sequence of operations that leads to the goal state is the plan, or at least a plan. Combinatoric explosion probably prevents simply trying all operations at all steps and checking if the resulting state is the goal. "finding  an optimal plan in even a simple blocks world domain has recently been shown to be NP-hard (Gupta and Nau 1990)."

    Post-1975, most planners work by successive elaboration of the plan using planning transformations such as expansion and ordering to make the plan more and more specific. The plan is done when all the actions in it are primitives. This maps pretty well to the existing work on swarm primitive behaviors. 

    Plans typically have a temporal ordering on their operations. Action-ordering plans describe plans directly as relations between actions, rather than states and predicates, so the conditions can be incompletely specified. 




