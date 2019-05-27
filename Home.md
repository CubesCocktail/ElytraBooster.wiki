## Getting Started

### Install the plugin

To start using the plugin just download ElytraBooster.jar, open your
server folder and put the file in the plugins folder. After this you can
reload the server, or enable the plugin using Plugman, and you will be
able to use ElytraBooster at its fullest\!

## Creating and deleting portals

### Create a portal

To create a portal you just need to type the command `/eb create [id]`
as a player. In this way you will create a portal named `[id]` at your
location having basic configurations. Note that to create portals you
need the permission `eb.admin.create` , that is set to true by default
for opped players.

### Using a portal

To use a portal you need to pass throught it while gliding with an
elytra, in this way you will be boosted, you can ever regain the
momentum you were constantly losing before, cool, isn't it? Just note
that the players need to have the permission `eb.portals.boost` to be
boosted, this permission is set to true by default.

### Delete a portal

As everything that's amazing, portal life comes to an end, sad but true.
To delete a portal you need to type the command `/eb delete [id]` ,
where `[id]` is the name of the portal you want to delete. To use this
command you need the permission `eb.admin.delete`.

## Modifying a portal

### /eb set Command

You can modify portal parameters ingame throught the command `/eb set
[id] [param:value,...]`, thanks to this command you can modify
completely a portal throught just one command\! `[id]` is the name of
the portal to modify, while `[param:value,...]` id the list of the
couples of param:value that will be modified. An example of a correct
set command is:

  -   
    `/eb set examplePortalId
    axis:y,initialVelocity:2.5,boostDuration:50`

Some parameters can't be modified due to the complexity of their values,
the parameters that can be modified throught the set command are
outlined by \* in the [following list of
parameters](Home#List_of_Parameters "wikilink").

### Modify portals.yml

To modify the portal parameters directly in the portals.yml
configuration file you need to strictly follow the yml syntax, or the
plugin won't be able to load the portals from the configuration. It's
recommended to take a backup of a good portals.yml file before making
massive modifications.

### /eb move Command

You can simply move a portal using the command ` /eb move [id]  `<x>` 
 `<y>`   `<z>, the parameters written inside angle brackets are
optional. If present the new portal center point will be the point of
the optional parameters, else the portal center point will be moved to
the player that is executing the command location.

## List of Commands

  - `/eb help [page]` Print the help message.
  - `/eb list[page]` List portals, use argument \[page\] to print other
    pages.
  - `/eb create [id]` Create a new portal.
  - `/eb delete [id]` Deletes the given portal.
  - ` /eb move [id]  `<x>`   `<y>`   `<z> Move the portal to your
    location or to the given coords, if present.
  - `/eb set [id] [param:value,...]` Sets the params to the values given
    in input.
  - `/eb near [radius]` List all the portals within \[radius\] blocks.
  - `/eb reload` Reloads ElytraBooster configs.
  - `/eb disable [id]` Disable the portal named \[id\].
  - `/eb enable [id]` Enablethe portal named \[id\].

## List of Parameters

The following parameters will be listed with the format `parameterName:
parameterType`, if some parameters need more informations or are enum
types, they will contain a link where all the useful informations can be
found.

\- \* means that this parameter can be modified throught the /set
command

\- <sup>\!</sup> means that this parameter is required to be in
portals.yml

  - world:String<sup>\!</sup> world where the portal is
  - x:double<sup>\!</sup> x coord of the portal center
  - y:double<sup>\!</sup> y coord of the portal center
  - z:double<sup>\!</sup> z coord of the portal center
  - axis:char\* defines the axis ot the portal
  - [initialVelocity:double\*](Boost_Velocity "wikilink")
  - [finalVelocity:double\*](Boost_Velocity "wikilink")
  - [boostDuration:int\*](Boost_Velocity "wikilink")
  - [isBlockOutline:boolean\*](Outlines "wikilink")
  - [outlineType:enum\*](Outlines "wikilink")
  - [cooldownType:enum\*](Outlines "wikilink")
  - [shape:enum\*](Shape-and-Measures "wikilink")
  - [measures:String*](Shape-and-Measures "wikilink")
  - [trail:enum\*](Trails "wikilink")
  - cooldown:int\* duration of the cooldown of the portal
  - [sorter:enum\*](Sorters "wikilink")
  - [portalsUnion:List](Portals_Union "wikilink")

## List of Permissions

  - eb.\*:

`   description: Wildcard ElytraBooster permission`  
`   default: op`

  -   - eb.portals.\*:

`   description: Wildcard portal usage permission`  
`   default: true`

  -   - eb.portals.boost:

`   default: true`

  -   - eb.admin.\*:

`   description: Wildcard portal editing permission`  
`   default: op`

  -   - eb.admin.create:

`   description: Portal creation permission`  
`   default: op`

  -   - eb.admin.delete:

`   description: Portal deletion permission`  
`   default: op`

  -   - eb.admin.help:

`   description: Show help message permission`  
`   default: op`

  -   - eb.admin.list:

`   description: List existing portals permission`  
`   default: op`

  -   - eb.admin.move:

`   description: Portal moving permission`  
`   default: op`

  -   - eb.admin.near:

`   description: List near portals permissio`  
`   default: op`

  -   - eb.admin.reload:

`   description: Reload plugin data permission`  
`   default: op`

  -   - eb.admin.set:

`   description: Set portal parameters`  
`   default: op`

## Configuration Files

### config.yml

config.yml is a simple file that only presents three parameters

` #If it is true, the plugin will send data to bstats, for statistical purposes`  
`  metrics: true`  
`  `  
`  #The interval between the drawing of two outlines`  
`  portalOutlineInterval: 4`  
`  `  
`  #The interval between two searches by the portal for players passing inside`  
`  portalCheckInterval: 1`

### portals.yml

portals.yml is a file that will store the informations about every
portal that will be loaded in the server, the modification of this file
is suggested only after taking a backup of it. The example of a
portals.yml file is:

` portal1:`  
`   world: world`  
`   x: -129.0`  
`   y: 154.0`  
`   z: 137.0`  
`   ...`
