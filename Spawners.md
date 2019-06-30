# Spawners

Spawners are invisible objects that will spawn some packages in the air that will boost the player if touched, they are a really cool way to add more depth to the elytra experience in your server!

## Creating and deleting spawners

### Create a spawner

To create a spawner you just need to type the command `/eb spawner create [id]`
as a player. In this way you will create a spawnernamed `[id]` at your
location having basic configurations. Note that to create spawners you
need the permission `eb.admin.create` , that is set to true by default
for opped players.

### Using a spawner

To use a spawner you just have to fly really near a package spawned in the air by it. Just note
that the players need to have the permission `eb.booster.boost` to be
boosted, this permission is set to true by default.

### Delete a spawner

As everything that's amazing, spawner life comes to an end, sad but true (i know, it's everything copied from Portals page).
To delete a spawner you need to type the command `/eb spawner delete [id]` ,
where `[id]` is the name of the spawner you want to delete. To use this
command you need the permission `eb.admin.delete`.

## Modifying a spawner

### /eb spawner list/near

You can modify spawner parameters ingame throught a really comfy GUI that will be opened throught the commands /eb spawner list/near: these commands will open an inventory where all the selected spawners will be listed, from here with a left click you will enter the spawner settings panel, where you will be able to modify every parameter throught some clicks.

### /eb spawner set Command

You can modify spawner parameters ingame throught the command `/eb spawner set
[id] [param:value,...]`, thanks to this command you can modify
completely a spawner throught just one command\! `[id]` is the name of
the spawner to modify, while `[param:value,...]` id the list of the
couples of param:value that will be modified. An example of a correct
set command is:

  -   
    `/eb spawner set exampleSpawnerId
    minRadius:3.0,initialVelocity:2.5,boostDuration:50`

### Modify spawners.yml

To modify the spawner parameters directly in the spawners.yml
configuration file you need to strictly follow the yml syntax, or the
plugin won't be able to load the spawners from the configuration. It's
recommended to take a backup of a good spawners.yml file before making
massive modifications.

### /eb spawner move Command

You can simply move a spawner using the command ` /eb spawner move [id]  `<x>` 
 `<y>`   `<z>, the parameters written inside angle brackets are
optional. If present the new spawner center point will be the point of
the optional parameters, else the spawner center point will be moved to
the player that is executing the command location.

## List of Spawner Commands

  - `/eb spawner help [page]` Print the help message.
  - `/eb spawner list` List portals.
  - `/eb spawner create [id]` Create a new spawner.
  - `/eb spawner delete [id]` Deletes the given spawner.
  - ` /eb spawner move [id]  `<x>`   `<y>`   `<z>  Move the spawner to your
    location or to the given coords, if present.
  - `/eb spawner set [id] [param:value,...]` Sets the params to the values given
    in input.
  - `/eb spawner near [radius]` List all the spawners within \[radius\] blocks.
  - `/eb spawner disable [id]` Disable the spawner named \[id\].
  - `/eb spawner enable [id]` Enable the spawner named \[id\].

## List of Parameters

The following parameters will be listed with the format `parameterName:
parameterType`, if some parameters need more informations or are enum
types, they will contain a link where all the useful informations can be
found.

\- \* means that this parameter can be modified throught the /set
command

\- <sup>\!</sup> means that this parameter is required to be in
portals.yml

  - world:String<sup>\!</sup> world where the spawner is
  - x:double<sup>\!</sup> x coord of the spawner center
  - y:double<sup>\!</sup> y coord of the spawner center
  - z:double<sup>\!</sup> z coord of the spawner center
  - [initialVelocity:double\*](Boost_Velocity "wikilink")
  - [finalVelocity:double\*](Boost_Velocity "wikilink")
  - [boostDuration:int\*](Boost_Velocity "wikilink")
  - [minRadius:double\*](Spawners-Range "wikilink")
  - [maxRadius:double\*](Spawners-Range "wikilink")
  - [maxEntities:int\*](Spawners-Range "wikilink")
  - [entity:enum\*](Entities "wikilink")
  - [trail:enum\*](Trails "wikilink")
  - cooldown:int\* duration of the cooldown of the portal
  - [boostActions:List](Actions "wikilink")