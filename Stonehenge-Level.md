Starting level - easiest. Earliest in the sequence as archaeologists date it to some time around 3000 BC.

S-shaped course, with 2 potential points to skip ahead.

Sections of the course are muddy. Landing in these places slows the player's ball, causing them to take several extra strokes to escape the mud.

Fallen stones form 2 ramps to skips turns of the S-shape. These ramps run the risk of the player landing and becoming stuck in the mud - risk + potential reward.

The inspiration from this level came from the structure of the Stonehenge ruin, the partly collapsed inner and outer rings of bluestone Sarsen stones, forming a sort of maze.

## Unique Behaviours:

As the start level, it has the main menu UI in front at the start. Both the ball and the score UI are disabled at runtime, and are enabled again once "Start" is clicked on the main menu. 

Particle system simulating rain attached to the main camera.

Mud sticking script. I added 2 functions to the BallMovement script, one that causes the "shotForce" to be reduced to 0.5, and affects the current Rigidbody Speed, which greatly reduces the speed of the ball, and another to set the shotForce back to the default (of 5). 

I then placed a script on the polygonal shapes I defined for muddy areas - "MudStick.cs". This script uses OnTriggerEnter and OnTriggerExit to call on the functions in the BallMovement script.

## Images:

### Miro Moodboard:
![](https://i.imgur.com/PyAH09j.png)

### Preliminary Sketch:
![](https://i.imgur.com/lxEWCTM.jpg)

### In-engine Screenshot:
![](https://i.imgur.com/TggmVsX.png)

## Attributions:

Henge rock texture: https://assetstore.unity.com/packages/2d/textures-materials/stone/rock-01-28673

Mud texture: https://assetstore.unity.com/packages/2d/textures-materials/floors/outdoor-ground-textures-12555

Grass texture https://assetstore.unity.com/packages/2d/textures-materials/grass-flowers-pack-free-138810

