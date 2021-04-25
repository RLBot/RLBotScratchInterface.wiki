Most blocks are part of the normal Scratch system, but there are some custom blocks that we made for Rocket League.

## Controls
These blocks control a virtual gamepad, and the gamepad controls the movement of your bot.

![](https://imgur.com/gsTRRnK.png)


### Number type controls
These controls are normally done with thumb sticks or triggers on a gamepad. They can be set to any number between -1 and 1, including 0, -0.35, 0.7, etc.
![](https://imgur.com/06BPXST.png)

- Throttle: Drives forward or backward. -1 is full reverse, 0 stands still, and 1 is full forward.
- Steering: -1 steers left, 0 goes straight, and 1 goes right.
- Pitch: If the car is in the air, pitch makes the front of it tilt up or down. -1 tilts down and 1 tilts up.
- Yaw: If the car is in the air, yaw makes the front of it tilt left or right. -1 tilts left and 1 tilts right.
- Roll: If the car is in the air, roll makes the car roll left or right. 1 rolls right and -1 rolls left.

### On / off type controls
These controls are normally done with buttons on a gamepad. The blocks can be "checked" or "unchecked" by clicking in the white area, like a normal checkbox on a webpage. You can also put in any diamond shaped block. When the block runs, the button on the virtual gamepad will be pushed down (and stay down) if it's checked, or released if unchecked. If the button is already pushed down and the block tries to push it down again, nothing will happen. **Note:** remember to release the jump button when your jump is over so you're ready to jump again in the future!

- Jump: Controls the jump button.
- Boost: Controls the boost button.
- Handbrake: Controls the handbrake button. Also known as "power slide."
- Use item: Controls the "use item" button. This is for rumble / spike rush game modes.

### The Virtual Gamepad
![](https://imgur.com/bzcU8Zw.png)

We show the current state of the virtual gamepad which Scratch uses to control the car inside Rocket League. It's there to build intuition about how the motion blocks translate into car behaviors.


## Sensing

These blocks give you information about what's going on in Rocket League. A lot of them are shaped like an arrow, which means they have information in (x, y, z) format (also known as a vector).

![](https://imgur.com/13EvKBa.png)

![](https://imgur.com/Llgmnle.png)

- 3D location: The position of your own car on the field.
- 3D velocity: The velocity of your own car. Shows your speed in the x, y, and z directions.
- Degrees to target: This block tells you how many degrees to the left or right your car would need to steer in order to line up with a certain target (like the ball, or a goal, or any x, y, z location).
- 3D pitch: The current pitch of your car.
- 3D roll: The current roll of your car.
- Boost amount: How much boost your car currently has in its meter. Goes from 0 to 100.
- Defending side: -1 if you bot is on blue team, 1 if you're on orange. Note that this is not very useful anymore, because now the system will pretend you're always on blue team. You can make a scratch program that only thinks from the blue perspective, and it will work fine on both teams.
- 3D location of ___: Gives the position on the field of any car, or the ball. Can also give the velocity instead. Your own car will not be in the list, because there are `3D location` and `3D velocity` blocks for that already.

Frequently asked question: Where's 3D yaw? It was never added because the "direction" block in the motion section works well enough in most situations.

## Operators

![](https://imgur.com/aPNkW7G.png)

![](https://imgur.com/pDawRKu.png)

- Vector __ + __: Adds two vectors together. Useful if you want a location that's offset from the car or ball.
- Vector __ - __: Subtract two vectors. This is useful for making a vector that points to the first input, from the second input.
- Magnitude of __: Gives the length of a vector. Useful for finding out a distance or a speed.
- Vector __ __ __: Makes a vector from x, y, and z values you enter. If you leave any blank they will be considered zero.
- Vector from text __: Makes a vector based on text in the format (0, 0, 0). This is useful for getting back to a vector shape if you're trying to use one stored in a variable.
- X of __: gives the x part of the vector as a number.
- Y of __: gives the y part of the vector as a number.
- Z of __: gives the z part of the vector as a number.
- __ normalized: resizes the vector so it has a length of 1.
- __ scaled by __: resizes the vector by multiplying by the given number.
- __ limited between __ and __: if the number is outside the given range, the block will change it to the closest end of the range. 
   - 3 limited between -1 and 1 gives 1. 
   - 0.5 limited between -1 and 1 gives 0.5.