Point sorters handle the sorting of the points of the outline.
Practically sorters will come in handy if used with a custom cooldown
and a custom cooldownType, as they will change the way the animation of
the outline during the cooldown process is visualized. There are three
available sorters:

  - *closing*
  - *random*
  - *none*

### Closing

The closing sorter is the default sorter used in portals, it can be
enabled too by adding to a portal the parameter:  
`sorter: closing`  
The cooldown animation will be displayed as an initial spot of
outlineType that grows in both ways, till he fills the entire outline.

### Random

The random sorter will shuffle the list of point, it can be enabled by
adding to a portal the parameter:  
`sorter: random`  
The cooldown animation consists in the outline points that are randomly
transformed in the outlineType till it fills the outline.

### None

Point sorting can be disabled by adding to a portal parameter:  
`sorter: none`  
Not sorting the points will actually result in a cool linear
transiction.

**Note**: No point sorting is not reccommended with union portals, if
they are using a cooldown outlines, since it might not work well
(actually it works well quite rarely).