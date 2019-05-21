Portals can have different shapes, this shape can be defined by
modifying the parameter shape of a portal. Each portal shape need a
specificly formatted measure string; it's important to provide a portal
a correct measure string, otherwise it won't work. There are currently
four types of shapes available for portals:

  - Circle
  - Square
  - Rectangle
  - Triangle

### Circle portals

Circle portals are the default shape of portals, but they can be created
too by adding to a portal (in the portals.yml config), the following
parameter:  
`shape: circle`

The circle portals need a measure string formatted in this way:  
`measures: [radius]`  
radius is a double type variable, so it can be any decimal number,
althought it's reccommended not to use values that are not multiple of
0.5

### Square portals

Square portals can be created by adding to a portal configuration the
following parameter:  
`shape: square`

Square portals need a measure string formatted in this way:  
`measures: [halflength]`  
halfLength is a double type variable, so it can be any decimal number,
althought it's reccommended not to use values that are not multiple of
0.5

### Rectangle portals

Rectangle portals can be created by adding to a portal configuration the
following parameter:  
`shape: rectangle`

Rectangle portals need a measure string formatted in this way:  
`measures: [halflength];[halfheight]`  
halfLength and halfHeight are double type variables, so they can be any
decimal number, althought it's reccommended not to use values that are
not multiple of 0.5

### Triangle portals

Triangle portals can be created by adding to a portal configuration the
following parameter:  
`shape: triangle`

Triangle portals need a measure string formatted in this way:  
`measures: [n1];[m1];[n2];[m2]`  
**Note**: The triangle is defined by three points, where the portal
center is the first point, the other two points are defined in the
measures string in such a way where n and m are the coords of the two
other points different from the axis of the portal. It's easier done
than said, here it is an example:  
examplePortal: world: world x: 100 y: 50 z: 50 axis: 'x' shape: triangle
measures: 20;70;20;30 In this example we can notice that the three
points defined by the triangle are:
\[100;50;50\],\[100;20;70\],\[100;20;30\], note that the x coord isn't
repeated in the measures string since the portal axis is 'x'.

**Important**: To avoid unwanted behaviors the points in a triangle are
better to be placed in a clockwise order relating to the positive
direction of the portal axis passing throught the centroid of the
triangle; in other words, if you remember the right hand grip rule, just
imagine your thumb is the positive direction of the portal axis and
close your other fingers, points should be ordered in the direction of
the closing