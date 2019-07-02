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

In this example, action1 and action2 are two actions whose syntax is defined in the following section.
boostActions provides the support to placeholders that will extract informations about the player that has been boosted, the explanation of these placeholders can be found on a following section of this page

### Actions ###

The syntax of an action string is the following: actionType[param1=value1;param2=value2;...]

The currently available types of actions are three, here they are listed with all their parameters, <sup>\!</sup> means that this parameter is required:

- *effect* give a potion effect to a player
  - *player:String<sup>\!</sup>* name of the player to apply the effect on
  - *type:String* type of the effect to apply [list here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html), default *increase_damage*
  - *duration:int* duration of the effect, default *20*
  - *level:int* level of the effect, default *0*
  - *particles:boolean* whether effect particles are visible, default *true*
  - *ambient:boolean* whether effect particles should be traslucid, default *true*
  - *icon:boolean* whether effect icon should be visible, default *true*
- *particle* spawn particles in a location
  - *world:String<sup>\!</sup>* world where to spawn particles
  - *x:double<sup>\!</sup>* x coord
  - *y:double<sup>\!</sup>* y coord
  - *z:double<sup>\!</sup>* z coord
  - *type:String* type of the particles, [list here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html), default *flame*
  - *count:int* number of particles to spawn, default *1*
  - *offset:double* offset of the location where the particles will be spawn, default *0*
  - *speed:double* speed of the particles, default *0*
  - *force:boolean* whether particles should be seen from far away, default *false*
- *sound* play a sound
  - *world:String<sup>\!</sup>* world where to play sound
  - *x:double<sup>\!</sup>* x coord
  - *y:double<sup>\!</sup>* y coord
  - *z:double<sup>\!</sup>* z coord
  - *type:String* type of the sound, [list here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)
  - *category:String* category of the sound, [list here], default *block_anvil_break*(https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/SoundCategory.html), default *master*
  - *pitch:double* pitch of the sound, default *1.0*
  - *volume:double* volume ot the sound, default *20*
- *heal* heals a player
  - *player:String<sup>\!</sup>* player to be healed
  - *amount:int* amount to heal, default *2*
- *damage* damages a player
  - *player:String<sup>\!</sup>* player to be damaged
  - *amount:int* amount to damage, default *2*
- *message* sends a message to a player
  - *player:String<sup>\!</sup>* player to send the message to
  - *message:String<sup>\!</sup>* message to send, you can use color codes

### PlaceHolders ###

Here is a list of possible arguments given by events and placeholders that come with them:

- *player*
  - *{player.name}:String* name of the player
  - *{player.world}:String* world of the player
  - *{player.x}:String* x coord of the player
  - *{player.y}:String* y coord of the player
  - *{player.z}:String* z coord of the player

### Example ###

Since the arguments seems pretty difficult to explain, i'll add here an example of list of actions fully comprehensive:

`myBooster:`  
`  world: myWorld`  
`  x: 100`  
`  y: 120`  
`  z: 130`  
`  boostActions:`  
`  - effect[player={player.name};type=speed;level=2]`  
`  - sound[world={player.world};x={player.x};y={player.y};z={player.z};volume=20]`  
`  - particle[world={player.world};x={player.x};y={player.y};z={player.z};type=villager_happy]`  