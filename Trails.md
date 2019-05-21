Trails are awesome particle effects that will come out from you during a
portal boost process. Four type of trails are currently available:

  - *none*
  - *simple*
  - *helix*
  - *rainbow*

### none

`trail: none` will completely disable the trails for a certain portal

### trail

`trail: simple[:particle]` will create behind you a simple trail, the
default particle is FIREWORKS\_SPARK, but you can chenge it simply by
adding the argument \[:particle\] after simple, for example if you want
to use flame particles you can write `trail: simple:FLAME` Full list of
particles can be found
[here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)

### helix

`trail: helix[:particle]` will create you an helix shaped trail, the
default particle is FLAME, but you can change it simply adding the
argument \[:particle\] after helix.

### rainbow

`trail: rainbow` will create behind you a redstone rainbow trail, that
will cycle throught every rainbow color.