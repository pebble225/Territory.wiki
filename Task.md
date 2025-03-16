A Task is an instanced block of data that a soldier interprets in order to perform a set of tasks.
## Lifetime
The lifetime of tasks is very short. It only lasts so long as it's details are determinedly unfulfilled.
## Types
### Claim
The claim task requires a target base and will provide an array of bases for the soldier to follow to the target base. A claim task is completed once the base is claimed by the owned faction.
### Intercept
The intercept task assigns a soldier to follow and attack a specific soldier. The task is completed if the soldier enters non faction territory while not assigned to claiming or either the soldier or target is destroyed. Multiple soldiers can be assigned to intercept the same soldier.
### Patrol
Patrol orders a soldier to move to a friendly base and wait there for some amount of time. This task is default for soldiers when they don't have a task assigned to them. Patrol is completed if the soldier is stationed at the target base and the set amount of time passed. Patrol is more likely to be assigned to a base near a border. A soldier patrolling can be interrupted with another task.