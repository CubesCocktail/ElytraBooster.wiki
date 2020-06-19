# Items

Items are just normal items that you can use to boost yourself with elytras. To use it you just need to right click having the defined item in hand in certain situations.

## Creating and deleting items

### Create an item

To create an item you just need to type the command `/eb item list`
as a player. The GUI will be opened, at the right bottom you can find a '+' sign, clicking it you will create a new item.

### Using a pad

The behaviour of the item depends on which type of boost has been chosen:
* _SimpleBoost_ to activate the item right click while gliding with elytras on air, just like when you use fireworks
* _VerticalBoost_ to activate the item right click while standing on ground with elytras equipped, and you will receive the same boost as the ones given by pads. Just notethat the players need to have the permission `eb.booster.boost` to be boosted, this permission is set to true by default.

### Delete an item

To delete an item you need to type the command `/eb item list`, this will open the items list. At this point you just need to right click the item you want to delete.

## Modifying a pad

### /eb item list

You can modify pad parameters ingame throught a really comfy GUI that will be opened throught the commands /eb item list: this command will open an inventory where all the items will be listed, from here with a left click you will enter the item settings panel, where you will be able to modify every parameter throught some clicks.

### Modify item.yml

To modify the pad parameters directly in the item.yml
configuration file you need to strictly follow the yml syntax, or the
plugin won't be able to load the pads from the configuration. It's
recommended to take a backup of a good item.yml file before making
massive modifications.

## List of Pad Commands

  - `/eb pad help` Print the help message.
  - `/eb pad list` List items.