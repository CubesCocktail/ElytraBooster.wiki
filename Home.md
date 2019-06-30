## Getting Started

### Install the plugin

To start using the plugin just download ElytraBooster.jar, open your
server folder and put the file in the plugins folder. After this you can
reload the server, or enable the plugin using Plugman, and you will be
able to use ElytraBooster at its fullest\!

### Work with Boosters

The concept of Boosters has been introduced in v1.2: a Booster is a general object that boosts a player flying with elytra. There are three types of Boosters available:

- [Portals](Portals "wikilink")
- [Spawners](Spawners "wikilink")
- [Pads](Pads "wikilink")

## List of Commands

  - `/eb help [page]` Print the help message.
  - `/eb reload` Reloads ElytraBooster config files.
  - `/eb portal help [page]` Print the portals help message.
  - `/eb spawner help [page]` Print the spawners help message.
  - `/eb pad help [page]` Print the pads help message.

## List of Permissions

  - eb.\*:

`   description: Wildcard ElytraBooster permission`  
`   default: op`

  -   - eb.boosters.\*:

`   description: Wildcard portal usage permission`  
`   default: true`

  -   - eb.boosters.boost:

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
`  `  
`  #The interval between two searches by the spawner entities for players passing nearby`  
`  spawnerCheckInterval: 1`  
`  `  
`  #config.yml file version`  
`  # DO NOT MODIFY`  
`  version: 1.2`  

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

### spawners.yml

spawners.yml is a file that will store the informations about every
spawnerthat will be loaded in the server, the modification of this file
is suggested only after taking a backup of it. The example of a
spawner.yml file is:

` spawner1:`  
`   world: world`  
`   x: -129.0`  
`   y: 154.0`  
`   z: 137.0`  
`   ...`

### pads.yml

pads.yml is a file that will store the informations about every
pad that will be loaded in the server, the modification of this file
is suggested only after taking a backup of it. The example of a
pad.yml file is:

` pad1:`  
`   world: world`  
`   x: -129.0`  
`   y: 154.0`  
`   z: 137.0`  
`   ...`
