When working with procedural generation, no single technique will solve all your problems. Most games combine SEVERAL different forms of procedural generation to get their desired results. We are going to use two today: (1) instantiating in a random grid, (2) instantiating along a path.

## 1) make simple modules in Maya
Make the following modules / tileset in Maya. Make sure you model on the grid so that objects align perfectly. Hold [X] before moving a vertex / edge / face to constrain movements to grid increments. Hold [D] to edit a pivot point.
- a wall module (5x5x5 cube)... place pivot point at center of bottom face.
- a floor module (5x1x5 flat cube)... place pivot point at center of top face.

## 2) make modules into prefabs in Unity
Drag the wall and floor objects into a scene, then make them into prefabs. Make sure they have Box Colliders.

## 3) make a new script called "PathInstantiate.cs", testing in-game after you finish each section
Translate the following pseudo-code into C# code:
     `// put this on an object, it will move around and drop floor modules like breadcrumbs

UPDATE:
If counter is less than 50, then:
    Generate random number from 0-100
    If number is less than 10, then turn left
    ... Else if number is 10-20, then turn right.
    Instantiate a floor tile
    Move forward 5 units
    Increment counter
`

## 4) make a new script called "GridInstantiate.cs", testing in-game after you finish each section
Translate the following pseudo-code into C# code:

