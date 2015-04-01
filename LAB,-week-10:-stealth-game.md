Stealth games are about avoiding or tricking NPCs. The player is weak but clever, and the NPC is strong but easily tricked. Testing visibility (or "line of sight") is a good way of practicing raycasting, and many action games usually at least a little bit of opportunity for stealth.

## 1) prototype a player character, and small test level, and top-down camera view
I would just use a cube, and Rigidbody AddForce() as we have been doing in this class already... you will also want a small room with some walls in the middle. Test your player and make sure it works.

## 2) prototype a NPC that walks around
Look at the \week10\ code... you will want an NPC that walks forward and turns left if it hits a wall, or right if it hits a wall, etc. do NOT make it random, that will make the NPC behavior difficult to predict and it won't be fun.

## 3) add "view cone" and "line of sight" calculation to the NPC
Okay, so DO NOT just copy the code from your classmate -- and don't just give the code to your classmate -- actually try to THINK THROUGH how to do this.

     Update:
     if the (ANGLE) between the NPC's forward direction vs. the vector from NPC to player is less than _____ ...
          ... then raycast between the NPC and the player. if there is nothing in-between...
                ... then that means the NPC can see the player, and should move toward the player.

Some tips:
* http://docs.unity3d.com/ScriptReference/Vector3.Angle.html
* http://docs.unity3d.com/Manual/UnderstandingVectorArithmetic.html (vector subtraction)

## 4) make a larger level, made of 3 rooms... the player must sneak past the NPC to get to the next room, and so on, until they reach the exit
* stealth levels often look like this: http://cdn.toucharcade.com/wp-content/uploads/2013/04/mzl.czjobymi.jpg they are often MULTICURSAL mazes
* prototype the box with just cubes for now

## 5) 