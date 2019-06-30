The velocity of the boost depends on three booster parameters:
boostDuration, initialVelocity and finalVelocity.

  - *boostDuration* is the duration in ticks of the boost process
  - *initialVelocity* is the velocity multiplier applied at the start of
    the boost process
  - *finalVelocity* is the velocity multiplier applied at the end of the
    boost process

The velocity multiplier is computed every tick with the formula:

![render](https://user-images.githubusercontent.com/29845538/58121777-753c9d00-7c08-11e9-9625-94bda6dd7f56.png)
, where *v<sub>n</sub>* is the velocity multiplayer at tick n of the
boost process, *v<sub>i</sub>* is the initialVelocity, *v<sub>f</sub>*
is the finalVelocity and *d* is the boostDuration
