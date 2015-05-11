#**Week 1**

##_The Door Problem_

>While reading this article, I was most struck with how deep specialization goes at a big company. Having an engineer (or potentially a team of engineers) working on just one small piece of a game seems very foreign to me, but it makes sense. The dev role that stuck out the most to me is the Monetization Designer - at first, I reeled back at the thought that AAA companies would utilize micro-transactions, but they are becoming part of big name games (see AC:Unity). I'd most enjoy working as a game-play programmer, and least enjoy working as a sound designer. 

##_Game Development_

>In my opinion, the term "game development" encompasses taking a thought (game design) and giving it form (the game). It differs so much from design, in that the developer is lackey to his/her tools. A truly rounded game developer needs to have a large toolset (or in the case of AAA, an extremely specific and specialized one). I'd say part of game development is easy; a developer can glean immense satisfaction from creating and innovating. I'd also say part of game development is ridiculously hard; a developer is bound by his/her code, engine, idea, and need to iterate on a model. The act can be frustrating or liberating. 

> ROBERT: Why wouldn't you want to be a sound designer? I hope you take the opportunity in this class to try doing some sound design! You may realize you actually like it, or at the very least, you'll enjoy / appreciate it more? Good reflection on emotions.



#**Week 2**

##_The 10 in 10Print_

>The 10 was used to increment code line numbers by 10, rather than 1, so that a programmer could add and edit lines of code later. While sounding useful, it's actually a bit restrictive in nature; the programmer is bound by a maximum of 9 lines of "editable" code. Also, nowadays we have phenomenal IDEs, which make managing and moving around code much easier, so having a restriction like the 10 seems archaic.

##_What does the code mean?_

>10 PRINT CHR$(205.5+RND(1)); : GOTO 10

>RND(1) randomly produces a number between 0 and 1.
>CHR$() changes an int value into a character. 
>205.5 gets rounded down on use to 205. 
>So, CHR$(205.5 + RND(1)) becomes one of the two: CHR$(205) or CHR$(206).
>PRINT prints the character created by CHR$(). 
>GOTO 10 tells the computer to return to the start of line 10.

>This code will create a map of \ and /, randomly generated, infinitely!

##_Software Studies vs. Platform Studies_

>Software studies focuses on the software behind game development; code architecture, code efficiency, digital space and the like. Platform studies focuses on the hardware behind game development; graphics load, CPU capabilities, etc. Both are relevant to game development, but I'd argue the AAA studios are much more interested in Platform studies than indie studios. In this course, we've been almost exclusively interested in the software side of game dev, and I don't think we'll end up spending much time on hardware. However, Platform Studies is very important for large games, especially those that try to maximize graphics on older platforms (such as Dark Souls 2 on PS3/XBOX360).

> Good reflection. Yes, we won't be spending much time on the platform side of things. We use Unity largely so we can avoid doing that, because it gets into a downright mess. Pre-Unity times were relative dark ages for indies, who couldn't match feature parity with AAA, and OSX and mobile weren't as important as a platform.



#**Week 3**

##_The Commodore64_

>The text argues that the main issue between the C64 Emulator and the actual C64 is the hardware. For one, the keyboard for the C64 is significantly different from modern keyboards, having many keys not available on current keyboards (and vice versa). Also, the display resolution and style of an old C64 is _drastically_ different from modern display options. Figure 15.5 is both excessive in its code style and ugly in its display. The 10PRINT code and display is much more concise and elegant.

##_Audio_

>The audio section at the end of the chapter is meant to show how different audio is as compared to graphics. Graphics can be stored in a packed, clean manner, and can be generated at runtime. Audio is a whole other beast; it cannot be "generated" as cleanly and easily as the C64 graphics, and the C64 does not have a pre-built audio system (as compared to the graphics system it has).

> Good reflection on emulator vs. hardware, and audio vs. graphics. I wish you went into a bit more detail with discussing the elegance or lack of elegance in figure 15.5.




#**Week 4**

##_Ports_

>I believe a strong port requires a solid transfer of the control system of the game. If in creating a port, a developer eschews the complexity or feel of the control system of the game, the user experience will suffer much more than if the developer reduced another quality, such as graphics. If you've played any of th Assassin's Creed iPhone games, you've experienced the horror of taking a complex combat system and dumbing it down to one or two button presses. 

>The developer also shouldn't force the exact control system of the original game onto the new port; this can also hamper the users enjoyment of the game. When Dark Souls was ported to PC, the keyboard control system was so horrid, the game was virtually unplayable without a PS3 or Xbox360 controller. Lots of users complained about this, and many were unable to play the game because of it.



##_Apple II_

>For porting to the Apple II, the developers had to change their code to deal with different values for forward and backward slashes (47 and 92, as compared to the 205/206 previously). Otherwise, the randomly generated map would not look normal at all on the Apple II.

##_Esoteric Languages_

>Esoteric languages are coding languages which do not put code development first. Instead, they aim to make some commentary on or example of code, be it about the visual display of the code or the code style itself. Because of this, esoteric languages are commonly very difficult to program in, and aren't used in mainstream production.




#**Midterm Pitch**

##_Conceptual_

>A being of light is caught in a desolate castle. The Dark is coming. The light must escape the ever growing dark, and must use the weapons of light to deter its growth.


##_Mechanical_

>The player can run in the 4 cardinal directions, and make their way down a hallway, or the player can turn [holding down X] and fire arrows at the coming dark [Space]. The arrows will slow down the dark, which has both a base and growing speed, but it will not stop the dark wall completely. The player moves at a significantly slower speed while aiming. While running down the hallway, the player must dodge pits of dark that will greatly slow its movement. 

##_Photo_
![Concept Photo](http://i.imgur.com/QFuHcAK.jpg)


#**Spring Break: Reading**

##_Unicursal vs. Multicursal_

>A unicursal maze is a maze with one singular path, not giving the maze runner a choice of which direction to turn. It's effectively a straight path bent into something that would look like a maze. A multicursal maze has wrong turns, dead ends, and may have multiple start and exit points. 

##_Claude Shannon's Mouse_

>Shannon's mechanical mouse "learned" how to solve a maze perfectly by "saving" the correct route. The first time through the maze, the mouse "blunders randomly" through the maze, eventually finding the exit but chance. The real trick is the array of electronic relays built under the maze, which record the "correct" path the mouse took in the first run. On the second run, the mouse speedily finishes the maze, using the correct path saved by the relays from the previous run.

##_A Maze Structure_

>A maze can represent a lot more than just a confusing structure. It can be challenging in its completion, difficult in its traversal, and satisfying in its shape and form. A maze runner can definitely gain a sense of satisfaction from completing a maze, and can be excited while solving it. 

#Spring Break: 868-HACK

##_Game and Proc Gen_

>868-HACK is a turn based rogue-like that is available on phone and computer. As the "hacker" you move across an 8 by 8 "data chip" level, aiming to Data Siphon credits and energy while avoiding or defeating the chips protective "daemons". The Proc Gen in 868-hack comes in its distribution of resources across each level, and its placement of larger "score blocks" on the data chip. The goal of the game is to rack up as many points as possible (not necessarily finishing the most levels). 


![SS 1] (http://i.imgur.com/nnesywS.jpg)
_Resources in red, blocks to break in blue, player in white._

##_Difficulty of the Proc Gen_

>The difficulty in developing the proc gen for 868-hack definitely lies in the distribution of resources and blocks across the level. The developer definitely had to spend time writing scripts to make sure both the resources and blocks do not get piled up close to each other. One "knob" the developer probably created was the amount of total resources per level, and played with it to increase/decrease difficulty in the game. Another knob the developer probably created was the number of daemons spawned both randomly and from blocks, also to adjust the difficulty of the game.

![SS 2] (http://i.imgur.com/bJlHPo1.jpg)
_Resource/Score in red, skills in blue, daemon in yellow._


#**Week 9: Reading**

##_Magnetic Core Memory_

>30.4 shows an implementation of magnetic core memory. 10_PRINT includes it to connect its discussion of maze and grid like structures and how computer memory had roots in those structures. 30.5 is trying to show that a maze (in this case the 10_PRINT maze) cannot consist of one iteration, or it cannot be made out of one individual column; it would be a pattern instead of a maze then. Mazes need both repetition in its creation, and randomness. 

##_Needlework and Programming_

>Needlework stores colored thread in a grid or grid-like pattern. Computers store hexidecimal or binary values in a virtual grid-like pattern. Needlework could be completely random in its colors, which would probably not create some meaningful image, or it can be ordered in a certain way to make a picture. The values on a computer can be random and mean nothing, or can be organized to create anything virtual.

> ROBERT: good reflection on the reading and how mazes "need repetition and randomness" at the same time

#**Week 10: Reading**

##_Gambling_
> Some people gamble because of chance. There's a thrill to leaving even a small part of someone's life or experience to chance. People can choose whether or not they gamble, effectively being in control of their "fate", but also enjoy the thrill of gambling, leaving their "fate" up to randomness/chance.

##_Chance Operation Vs Randomness_
> A chance operation has limits in its generation of a random element. Be it a minimum or maximum range, or a psuedorandom choosing algorithm, a chance operation is still not completely random. Randomness has absolutely no buounds, and effectively has no "choice" step; the act of choosing means that the random had to be generated by something finite to begin with.

##_True Randomness_
> By generating a random number, someone has to create a process to generate it. That means there are some bounds and some level of control included in the random number. It's effectively impossible to generate a truly random range or number, because generating or procuring it requires bounds or control of some form.

#**Week 11: Reading**

##_Why_

> Darius wrote Jagged Alliance 2 so that he could break down a game that he truly enjoyed to the extent that he saw fit. He was disappointed with "Killing is Harmless", a book breaking down Spec Ops: The Line. He wants Jagged Alliance 2 to be a healthy breakdown of the game, with a more objective, fact-based view.

##_Sir-Tech_

> Sir-Tech started with spoons; a hobbyist working on figuring out costs for shipping souvenir spoons. It's important because it started with just a hobbyist, working on a hobby, and that's how most games were created at that point. 

##_Jagged Alliance 1_

> Part of the reason JA1 failed was it's concurrent release with XCOM. While Ian Currie believed that JA1 was a better implementation than XCOM, it still was overshadowed by the release, and ultimately failed. 


##_Jagged Alliance 2_

> JA2 is an on-grid, turn-based strategy game focused on controlling units and squads in a human war. There are multiple weapons, unique members, and a system of commands to control a squad moving through the level. 

#**Week 12** 

##_Canadia!_

> Kazemi thinks the JA series is more "Canadian" due to it's address of multiculturalism. Canada's multiculturalism fosters individuality in your culture, whereas American multiculturalism is more focused on the blending of all cultures together.

##_Realism_

>JA2 is not realistic. While Kazemi points out that the developers put a lot of effort into the development of realistic guns (to pander to their user base), the game design and feel does not read as realistic.

##_Game Industry_
> The most major change between the 1990s and 2000s game industry is the graphics and processing power. Now (and in the 2000s for the most part), dropping any character or object into a game is not expensive, whereas in the 90s it was extremely process-expensive. Decisions had to be made about every single small aspect of a game that could cost more memory or more processing power.


#**Week 14: Reading**

##_Coder Comments_
> The JA2 team used code to comment out large blocks of code, and used block comments to break down what or how code was functioning. 

##_Greatest Attack Value_
> The JA2 "greatest attack value" algorithm was not actually to solve for the highest damage, but instead was an algorithm to determine who a soldier should attack next. It figures out if it's practical to attack an enemy, whether or not an enemy is worth attack (in case it's dead or incapacitated), and whether or not the soldier can attack effectively. 

##_Data Driven Design_
> Data driven programming and design focuses on splitting game logic and game data, so that game logic can be edited and adjusted without worrying about needing to change the game data. On a similar note, developers can easily tweak game data and values without worrying if that will effect the game logic, which allows for rapid prototyping and tweaking.

##_Crunch_
> Crunch is effectively a workflow that is effectively unpaid overtime. Teams will dedicate well over the standard 40 hour work week, without extra pay, in order to improve or fix their game. JA2 was horrendously caught up in crunch, to the point where the team delivered an ultimatum to Ian Currie. They said unless Currie fulfills their requests, they were going to leave JA2. Luckily, Currie agreed to their requests.
