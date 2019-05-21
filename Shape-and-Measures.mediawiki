Portals can have different shapes, this shape can be defined by modifying the parameter shape of a portal. Each portal shape need a specificly formatted measure string; it's important to provide a portal a correct measure string, otherwise it won't work.
There are currently four types of shapes available for portals:
*Circle
*Square
*Rectangle
*Triangle

=== Circle portals ===
Circle portals are the default shape of portals, but they can be created too by adding to a portal (in the portals.yml config), the following parameter:
<code>shape: circle</code>

The circle portals need a measure string formatted in this way:
<code>measures: [radius]</code>

=== Square portals ===
Square portals can be created by adding to a portal configuration the following parameter:
<code>shape: square</code>

Square portals need a measure string formatted in this way:
<code>measures: [halflength]</code>

=== Rectangle portals ===
Rectangle portals can be created by adding to a portal configuration the following parameter:
<code>shape: rectangle</code>

Rectangle portals need a measure string formatted in this way:
<code>measures: [halflength];[halfheight]</code>

=== Triangle portals ===