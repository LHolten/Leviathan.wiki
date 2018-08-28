There is one constraint that all types of play except ultimate play adhere too:

When the whole game is flipped along the x-axis, we get another playable and possible situation.
The action in this situation should then also be flipped.

```
when for game_state:
    all x parts => -(all x parts)
    all rotation based stuff => -(all rotation based stuff)
    the rest => the rest
then for controls:
    steer => -(steer)
    yaw => -(yaw)
    roll => -(roll)
    the rest => the rest
```