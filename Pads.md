# Pads

Pads are little ground portals that will give an upward boost to the player that will pass on them and that presses F

## Creating and deleting pads

### Create a pad

To create a pad you just need to type the command `/eb pad create [id]`
as a player. In this way you will create a pad named `[id]` at your
location having basic configurations. Note that to create pads you
need the permission `eb.admin.create` , that is set to true by default
for opped players.

### Using a pad

To use a pad you just havego on them and press F. Just note
that the players need to have the permission `eb.booster.boost` to be
boosted, this permission is set to true by default.

### Delete a pad

As everything that's amazing, pad life comes to an end, sad but true (i know, it's everything copied from Portals page).
To delete a pad you need to type the command `/eb pad delete [id]` ,
where `[id]` is the name of the pad you want to delete. To use this
command you need the permission `eb.admin.delete`.

## Modifying a pad

### /eb spawner list/near

You can modify pads parameters ingame throught a really comfy GUI that will be opened throught the commands /eb pad list/near: these commands will open an inventory where all the selected pads will be listed, from here with a left click you will enter the pad settings panel, where you will be able to modify every parameter throught some clicks.

### /eb pad set Command

You can modify pad parameters ingame throught the command `/eb pad set
[id] [param:value,...]`, thanks to this command you can modify
completely a pad throught just one command\! `[id]` is the name of
the pad to modify, while `[param:value,...]` id the list of the
couples of param:value that will be modified. An example of a correct
set command is:

  -   
    `/eb pad set examplePadId
    horizontalVelocity:2.5,cooldown:50`

### Modify pads.yml

To modify the pads parameters directly in the pads.yml
configuration file you need to strictly follow the yml syntax, or the
plugin won't be able to load the pads from the configuration. It's
recommended to take a backup of a good pads.yml file before making
massive modifications.

### /eb pad move Command

You can simply move a pad using the command ` /eb pad move [id]  `<x>` 
 `<y>`   `<z>, the parameters written inside angle brackets are
optional. If present the new pad center point will be the point of
the optional parameters, else the pad center point will be moved to
the player that is executing the command location.

## List of Pad Commands

  - `/eb pad help [page]` Print the help message.
  - `/eb pad list` List pads.
  - `/eb pad create [id]` Create a new pad.
  - `/eb pad delete [id]` Deletes the given pad.
  - ` /eb pad move [id]  `<x>`   `<y>`   `<z>  Move the pad to your
    location or to the given coords, if present.
  - `/eb pad set [id] [param:value,...]` Sets the params to the values given
    in input.
  - `/eb pad near [radius]` List all the pads within \[radius\] blocks.
  - `/eb pad disable [id]` Disable the pad named \[id\].
  - `/eb pad enable [id]` Enable the pad named \[id\].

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
  - [verticalVelocity:double\*](Vertical-Boost "wikilink")
  - [horizontalVelocity:double\*](Vertical-Boost "wikilink")
  - [trail:enum\*](Trails "wikilink")
  - cooldown:int\* duration of the cooldown of the portal
  - [visual:enum\*](Visuals "wikilink")
  - [boostActions:List](Actions "wikilink")