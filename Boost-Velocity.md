The velocity of the boost depends on three portal parameters:
boostDuration, initialVelocity and finalVelocity.

  - boostDuration is the duration in ticks of the boost process
  - initialVelocity is the velocity multiplier applied at the start of
    the boost process
  - finalVelocity is the velocity multiplier applied at the end of the
    boost process

The velocity multiplier is computed every tick with the formula:
![f1]

[f1]: https://chart.apis.google.com/chart?cht=tx&chl=v_n = v_i * (\\frac{v_f}{v_i})^\\frac{n}{d}