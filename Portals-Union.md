Portals Union is literally a fantastic feature, that will allow you to
create portals of complex shapes, just using union and intersections
between other portal shapes.

To define a portal whose shape is complex, you just need to set the
following parameter:

`portalsUnion:`  
`  - portal1`  
`  - portal2`  
`  - ...`

However, the syntax of the portals that are passed to the portalsUnion
are quite different than usual; to define a union portal you just need
to write a string formatted this way:  
`- *portalShape:centerX:centerY:centerZ:portalMeasures:isIntersecate*`  
Where [*portalShape*](Shape-and-Measures "wikilink") is the shape of the
portal, *centerX/Y/Z* are the coord of the center of the portal,
[*portalMeasures*](Shape-and-Measures "wikilink") is a valid string
associated with the *portalShape*, and *isIntersecate* is a boolean
(true/false), that if it's true, will intersecate the portals, if it's
false, will unite them.

Actually is not that hard mh? Just note that the order of the strings in
portalsUnion matters, because intersection and union operation will be
performed in the order of the list, so:

`- portal1`  
` - portal2 is different from:`  
`- portal2`  
` - portal1`

The following is an example of a correct union of portals:

`exampleUnion:`  
`   world: world`  
`   x: 100`  
`   y: 100`  
`   z: 100`  
`   axis: 'x'`  
`   shape: circle`  
`   measures: 10`  
`   portalsUnion:`  
`   - square:100:110:100:8:false`  
`   - circle:100:105:105:12:true`

**Note**: the coords of the axis **must be** the same for all the
portals of a union; if the axis value is 'x', and the x of the center of
the main portal is 100, all the union portals must have 100 as centerX
value.

**Important**: Before working with portals unions is recommended to take
a backup of the portals.yml file, since errors are very frequent and
could break yml syntax.