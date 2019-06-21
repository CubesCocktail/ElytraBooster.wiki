# Portals

Portals are shaped objects that will boost the players passing inside it, they are actually really cool! They come in with interesting features and massive possibilities of customization, to discover everything about them read this wiki page carefully.

## Creating and deleting portals

### Create a portal

To create a portal you just need to type the command `/eb portal create [id]`
as a player. In this way you will create a portal named `[id]` at your
location having basic configurations. Note that to create portals you
need the permission `eb.admin.create` , that is set to true by default
for opped players.

### Using a portal

To use a portal you need to pass throught it while gliding with an
elytra, in this way you will be boosted, you can ever regain the
momentum you were constantly losing before, cool, isn't it? Just note
that the players need to have the permission `eb.booster.boost` to be
boosted, this permission is set to true by default.

### Delete a portal

As everything that's amazing, portal life comes to an end, sad but true.
To delete a portal you need to type the command `/eb portal delete [id]` ,
where `[id]` is the name of the portal you want to delete. To use this
command you need the permission `eb.admin.delete`.

## Modifying a portal

### /eb portal list/near

You can modify portal parameters ingame throught a really comfy GUI that will be opened throught the commands /eb portal list/near: these commands will open an inventory where all the selected portals will be listed, from here with a left click you will enter the portal settings panel, where you will be able to modify every parameter throught some clicks.

### /eb portal set Command

You can modify portal parameters ingame throught the command `/eb portal set
[id] [param:value,...]`, thanks to this command you can modify
completely a portal throught just one command\! `[id]` is the name of
the portal to modify, while `[param:value,...]` id the list of the
couples of param:value that will be modified. An example of a correct
set command is:

  -   
    `/eb portal set examplePortalId
    axis:y,initialVelocity:2.5,boostDuration:50`

The parameters that can be modified throught the set command are
outlined by \* in the [following list of
parameters](Home#List_of_Parameters "wikilink").

### Modify portals.yml

To modify the portal parameters directly in the portals.yml
configuration file you need to strictly follow the yml syntax, or the
plugin won't be able to load the portals from the configuration. It's
recommended to take a backup of a good portals.yml file before making
massive modifications.

### /eb portal move Command

You can simply move a portal using the command ` /eb portal move [id]  `<x>` 
 `<y>`   `<z>, the parameters written inside angle brackets are
optional. If present the new portal center point will be the point of
the optional parameters, else the portal center point will be moved to
the player that is executing the command location.

## List of Portal Commands

  - `/eb portal help [page]` Print the help message.
  - `/eb portal list[page]` List portals, use argument \[page\] to print other
    pages.
  - `/eb portal create [id]` Create a new portal.
  - `/eb portal delete [id]` Deletes the given portal.
  - ` /eb portal move [id]  `<x>`   `<y>`   `<z> Move the portal to your
    location or to the given coords, if present.
  - `/eb portal set [id] [param:value,...]` Sets the params to the values given
    in input.
  - `/eb portal near [radius]` List all the portals within \[radius\] blocks.
  - `/eb portal disable [id]` Disable the portal named \[id\].
  - `/eb portal enable [id]` Enablethe portal named \[id\].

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