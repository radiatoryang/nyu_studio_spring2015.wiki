When working with procedural generation, no single technique will solve all your problems. Most games combine SEVERAL different forms of procedural generation to get their desired results. We are going to use two today: (1) instantiating in a random grid, (2) instantiating along a path.

## 1) make simple modules in Maya
Make the following modules / tileset in Maya. Make sure you model on the grid so that objects align perfectly. Hold [X] before moving a vertex / edge / face to constrain movements to grid increments. Hold [D] to edit a pivot point.
- a wall module (5x5x5 cube)... place pivot point at center of bottom face.
- a floor module (5x1x5 flat cube)... place pivot point at center of top face.

## 2) make modules into prefabs in Unity
Drag the wall and floor objects into a scene, then make them into prefabs. Make sure they have Box Colliders.

## 3) make a new script called "PathInstantiate.cs", and translate this pseudocode:

    // put this on a small cube, it will move around and drop floor modules like breadcrumbs
    UPDATE:
    If counter is less than 50, then:
        Generate random number from 0.0f to 1.0f
        If number is less than 0.25f, then rotate 90 degrees
        ... Else if number is 0.25f-0.5f, then rotate -90 degrees
        Instantiate a floor tile prefab at current position
        Move forward (with respect to rotation) by 5 units
        Increment counter
    Else
        Destroy self
    // when you are done, make sure you test this and it's working

## 4) make a new script called "GridInstantiate.cs", and translate this pseudocode

    // put this on a small cube, it will instantiate a grid of 5x5 floors with random walls
    START:
    for ( integer X starts at zero; as long as X is less than 5; increment X):
        for ( integer Z starts at zero; as long as Z is less than 5; increment Z):
            Generate a temporary Vector3 "pos" of "(X * 5, 0, Z * 5) + current position"
            70% chance to instantiate a floor tile prefab at "pos"
            25% chance to instantiate a wall tile prefab at "pos"
            5% chance to instantiate nothing
    Destroy self
    // when you are done, make sure you test this and it's working

## 5) connect the two systems
- edit PathInstantiate prefab to have a ___% chance of creating a GridInstantiate prefab
- edit GridInstantiate prefab to have a ___% chance of creating another PathInstantiate prefab
- edit PathInstantiate prefab to be a trigger, and OnTriggerEnter it will delete any object that enters it (why?)
- in Start for each script, randomize the % chances (and any other parameter) with certain bounds... make sure the system will sometimes produce lots of rooms or lots of hallways, lots of bendy hallways or lots of straight hallways, big rooms and small rooms, etc.

## 6) setup your game camera to visualize it properly
- move the game camera to a location high above the world, and point it down, so we can see the entire map
- change the default Unity colors
- let us press [R] in-game to re-generate a map
- with UI text objects, name your procedural generation system ("AwesomeGen", "RichardGen", etc.) and display a tooltip that tells us we can press [R]
- publish as a webplayer

## 7) art-pass (optional)
- in Maya, add additional geometry on top of your floor tile, based on one of the designs from 10PRINT pg. 73 in the "Regularity" chapter (pg. 87 in PDF)... make sure you use "Mesh > Combine" to combine any meshes, and make sure the mesh is named the same and the pivot point stays the same
- adjust any floor tile instantiation code in Unity to randomly rotate the clone 0-270 degrees on Y axis, thus producing your own 10PRINT variant, kind of

## MORE INFORMATION:
This is adapted from the Vlambeer method used for Nuclear Throne. http://www.vlambeer.com/2013/04/02/random-level-generation-in-wasteland-kings/