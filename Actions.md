Actions are simple tasks that will be executed during certain events. You can define a list of actions to be performed during an event just by adding as a parameter to the desired booster in the .yml file a list of strings, each one representing an action, writing as key the id of the event you want them to be triggered by.

### Events ###
Currently there is only one event available, that is *boostActions* and it's triggered everytime a player is boosted by a booster.
To define a list of actions to perform when this event is triggered, just add to the desired booster the following lines:

` booster1:`  
`   world: world`  
`   x: -129.0`  
`   ...`  
`   boostActions:`  
`   - action1`  
`   - action2`  
`   - ...`  

In this example, action1 and action2 are two actions whose syntax is defined in the following section