# State Tree Information
* ~~Evaluators~~ Global Tasks basically gather data to be used in the state tree
* Enter Conditions are used on leaf nodes to see whether a leaf should be executed
* Tasks from ST are like BT, execute logic
* Transitions allow the state tree to go to other branches based on a condition
* Category for UPROPERTY in InstanceData determines what kind of value it is (Input, Output, Context)

There is extremely helpful information regarding State Trees here: [Unreal Engine State Tree](https://dev.epicgames.com/community/learning/tutorials/lwnR/unreal-engine-your-first-60-minutes-with-statetree)

More helpful information located here: [Unreal Engine State Tree Information](https://docs.unrealengine.com/5.0/en-US/overview-of-state-tree-in-unreal-engine/)

# Designing Logic
* If your tasks are sequential and not async, you can simply place them within a child branch.
* The order that you place your tasks within a branch determines the execution order. (top to bottom)
* If your tasks are async and require time to evaluate. One solution is to run the task in a parent node. Then, have a child node listen for when the async action is finished. An example is shown in the StateTreeExample plugin and also in the City Sample project for finding/claiming/using smart objects.
* It is not required to return successful/failure when a task is finished. For example, a task whose sole purpose is to find a random location on the map does not need to return successful when it finds a spot. This is because the move to task which uses the location will tell the state tree when its finished.

# Mass State Tree
* Designing a task to work with mass requires C++ and some boilerplate code
