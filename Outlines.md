Outlines are the visual representation of the area of a portal, it comes
in three different types:

  - *block*
  - *particle*
  - *none*

*block* an *particle* outlines presents two additional parameters:

  - *outlineType*
  - *cooldownType*

Where *outlineType* represents the type of the block/particle will be
displayed by default, while *cooldownType* represents the type of the
block that will be displayed when the portal is on cooldown

### Block Outline

Portal outlines are block outlines by default. You can obtain block
outlines too with the following parameter:  
`isBlockOutline: true`  
In this case both *outlineType* and ''cooldownType **must be** material
values. All the available materials are listed
\[here\](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)

### Particle Outline

Portal particle outlines can be obtained by setting the following
parameter:  
`isBlockOutline:false`  
In this case both *outlineType* and ''cooldownType **must be** particle
values. All the available particles are listed
\[here\](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)
You can set particle outline's speed by just appending to the *outlineType* or to the *cooldownType* a string having the following format: ` :double `, so the final result will be something like:
`outlineType: FLAME:0.02`  

### No Outline

You can disable outlines by setting up the following parameters:  
`isBlockOutline: true`  
`outlineType: AIR`  
In this way the outline won't be displayed at all, this option is useful
if you want to create custom builds around the portals.