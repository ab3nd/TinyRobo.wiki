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

    World states can be traversed by applying rules whose preconditions are met to the current state, leading to a new state. A sequence of operations that leads to the goal state is the plan, or at least a plan. Combinatoric explosion probably prevents simply trying all operations at all steps and checking if the resulting state is the goal. "finding  an optimal plan in even a simple blocks world domain has recently been shown to be NP-hard (Gupta and Nau 1990)." Attempts have been made to minimize the search space with e.g. A* and the graph traverser (Doran and Michie 1966). 

    Post-1975, most planners work by successive elaboration of the plan using planning transformations such as expansion and ordering to make the plan more and more specific. The plan is done when all the actions in it are primitives. This maps pretty well to the existing work on swarm primitive behaviors. 

    Plans typically have a temporal ordering on their operations. Action-ordering plans describe plans directly as relations between actions, rather than states and predicates, so the conditions can be incompletely specified. 

    "Planning involving conditional effects has been shown to be undecidable" (What does this mean?)

    Attempt to perform those actions that cause the current state to more closely resemble the goal state. This sounds like it would have problems with local minima and with calculating distances between states. Backtracking during the generation of the plan allows escape from minima, since a minimum ends without reaching the goal. If you don't care about optimality, the system could just do a depth-first search looking for the goal and take whatever result comes up first. Guiding with domain heuristics helps if they're available. 

   If there are multiple unrelated goals, backtracking can cause undoing one to undo parts of another. Smarter planners cited by the original paper as "Hayes(1975); Stallman and Sussman(1977); Daniel(1983); and, to some extent, Stefik (1981a, 1981b)."




    


