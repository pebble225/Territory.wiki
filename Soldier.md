A soldier is an entity that exists in the game space. Soldiers can move and station in bases. They have the ability to claim bases and fight other soldiers.
## Lifetime
Soldiers can theoretically exist through the lifetime of the simulation but are likely to be destroyed through combat or the defeat of a faction.
## Senses
A soldier can sense:
- Other soldiers its colliding with
- Other soldiers at a base its stationed at
## States
### Stationing
Stationing is a state where a soldier is physically located at a stationed base and does not have a target base.
### Capture
Capture is a subset of stationing state where it is stationed and capturing a base.
### Travelling
Travelling is a state where a soldier is not stationed at a base and physically moves to a target base.
### Travel Combat
Travel combat is a behavior where a soldier is engaged with another soldier it collides with. This state will interrupt any task following. If the soldier wins in combat, it will return to its travelling state. If it fails, it will be destroyed.
### Base Combat
Base combat is a state that is initiated when a soldier is stationed at a base and an enemy soldier is also stationed at a base. The state will interrupt and task following until the state concludes. If the soldier wins in combat, it will return to its stationing state. If it fails, it will be destroyed.
## Following Orders
### Moving Orders
Moving is dictated by a task the soldier is following. The task will generate an array of bases for the soldier to travel to. When a soldier has this task, it will repeatedly travel along the path provided by the task. Once it reaches its destination base, it will enter the capture state until the base is 