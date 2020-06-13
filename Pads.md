# Pads

Pads are little ground portals that will give an upward boost to the player that will pass on them and that presses F

## Creating and deleting pads

### Create a pad

To create a pad you just need to type the command `/eb pad list`
as a player. The GUI will be opened, at the right bottom you can find a '+' sign, clicking it you will create a new pad at your location.

### Using a pad

To use a pad you need to stand on it and then press F, in this way you will be boosted vertically and your elytra will open automatically. Just note
that the players need to have the permission `eb.booster.boost` to be
boosted, this permission is set to true by default.

### Delete a pad

As everything that's amazing, pad life comes to an end, sad but true.
To delete a pad you need to type the command `/eb pad list`, this will open the pad list. At this point you just need to right click the pad you want to delete.

## Modifying a pad

### /eb pad list/near

You can modify pad parameters ingame throught a really comfy GUI that will be opened throught the commands /eb pad list/near: these commands will open an inventory where all the selected pads will be listed, from here with a left click you will enter the pad settings panel, where you will be able to modify every parameter throught some clicks.

### Modify pad.yml

To modify the pad parameters directly in the pad.yml
configuration file you need to strictly follow the yml syntax, or the
plugin won't be able to load the pads from the configuration. It's
recommended to take a backup of a good pad.yml file before making
massive modifications.

## List of Pad Commands

  - `/eb pad help [page]` Print the help message.
  - `/eb pad list[page]` List pads, use argument \[page\] to print other
    pages.
  - `/eb pad near [radius]` List all the pads within \[radius\] blocks.