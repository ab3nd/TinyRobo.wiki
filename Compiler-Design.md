### Compiler vs. Planner

The compiler has some aspects of a planner, in that it has to decompose the user task into a set of primitives that execute on the robot. 

However, it can't be a full-on planner, because in the ideal case (limited communications, send program and let it go) the plan will rapidly become obsolete. It has to plan the actions the robot will need to take and the conditions to take them under, rather than just a list of actions to undertake

### Input 

A sequence of identified user gestures

### Output

A robot program consisting of a list of (guard, rate, action) tuples. Actions are primitive behaviors, there's a page in the wiki on those. Guards are booleans on world state, so the sensors will possibly have to have a fixed set of world states that can be understood (rather than e.g. the very many values a floating point sensor reading could detect). 
