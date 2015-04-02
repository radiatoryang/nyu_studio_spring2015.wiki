Stealth games are about avoiding or tricking NPCs. The player is weak but clever, and the NPC is strong but easily tricked. Testing visibility (or "line of sight") is a good way of practicing raycasting, and many action games usually at least a little bit of opportunity for stealth.

## 1) prototype a Diablo-style player character, and small test level
I would just use a cube, and Rigidbody AddForce() as we have been doing in this class already... you will also want a small room with some walls in the middle. Test your player and make sure it works. You'll need vector subtraction -- http://docs.unity3d.com/Manual/UnderstandingVectorArithmetic.html (vector subtraction)

     Update:
     If player clicks...
         Raycast from mouse cursor.
              remember RaycastHit impact point as (destination)

     set (moveDirection) = vector from (current position) to (destination)
     normalize (moveDirection)
     addforce in (moveDirection)

## 2) prototype a NPC that walks around
Look at the \week10\ code... you will want an NPC that walks forward and turns left if it hits a wall, or right if it hits a wall, etc. do NOT make it random, that will make the NPC behavior difficult to predict and it won't be fun.

## 3) depending on your comfort with code, either do 3A (simpler) or 3B (more detailed and complex

## 3a) SIMPLER: if there's any line of sight between NPC and player, make NPC move toward player

     Update:
     If raycast between (player position) and (npc position) is FALSE...
          then make NPC move toward player
     Else
          then make NPC move forward
          if raycast from (npc position) to (1 unit in front of NPC) is TRUE...
               then NPC should rotate 90 degrees

## 3b) MORE COMPLEX: add "distance" and "view cone" and "line of sight" calculation to the NPC. 
Some tips:
* https://docs.unity3d.com/es/current/ScriptReference/Vector3.Distance.html
* http://docs.unity3d.com/ScriptReference/Vector3.Angle.html
* http://docs.unity3d.com/Manual/UnderstandingVectorArithmetic.html (vector subtraction)

pseudocode:
      
<pre>Update:
     make a bool "isCloseEnough" = is DISTANCE between the NPC and the player is less than ____ ?
     make a bool "isInViewCone" = is ANGLE between (NPC's forward direction) vs. (line from NPC to player) is less than _____?
     make a bool "isInLineOfSight" = raycast between the NPC and the player
     if ( isCloseEnough AND isInViewCone AND isInLineOfSight )
          ... then that means the NPC can see the player, and should move toward the player.
          ... also, make the NPC turn (RED)
     else, move normally, and NPC turns (BLUE), etc.</pre>

## 4) expand the test room, add an "exit" for players to try to reach, try different NPC placement for the room
* stealth levels often look like this: http://cdn.toucharcade.com/wp-content/uploads/2013/04/mzl.czjobymi.jpg they are often MULTICURSAL mazes
* prototype with just cubes for now!

## 5) you have a "core" prototyped now! but what is missing? start solving edge cases
* what happens if the NPC catches the player? should the player lose health, or die instantly, or what?
* what happens if the NPC chases a player, but the player breaks line of sight? should the NPC stop instantly, or go back to where it first saw the player? can we even code that? (hint: probably no) what DO we know how to do?

## 6) add ONE (1) way for the player to affect NPCs without being detected. some suggestions:
* "gates" that the player can open or close (this would be the easiest, just a block we can toggle)
* "mine" that destroys any NPCs that touch it (use a trigger, and check the activator tag in OnTriggerEnter)
* "bait" that makes any nearby NPCs move toward it (raycast between bait and nearby NPCs, etc.
* the player can "backstab" an NPC if the player sneaks up behind it and gets close (reverse the step 3 procedure)
