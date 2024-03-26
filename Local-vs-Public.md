Locality, for this mod, mainly refers to the avaliability of object variables over the network. While Private may make more sense for variables, Local was chosen as the [identifier](https://github.com/Anderanged/Daisys-ResourcePool-Framework/wiki/System-Overview#functions-and-variable--event-locality) to better reflect on which machine the pool variables are stored given [object locality](https://community.bistudio.com/wiki/Multiplayer_Scripting#General_information_about_locality).

**Local functions** will keep the object's pool variables local to the machine on which the function was executed, and raise CBA events on the same local machine. Intended for use by a single client, client-side.

**Public functions** will broadcast the object's pool variables over the network to all connected machines, and raise CBA events on the server machine. Intended for use by multiple clients in a multiplayer environment.

## See Also
[Multiplayer Scripting (BIS wiki)](https://community.bistudio.com/wiki/Multiplayer_Scripting)