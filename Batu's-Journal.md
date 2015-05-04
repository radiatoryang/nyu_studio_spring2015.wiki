## Week 13

As always comments are used to help people differentiate and understand different code pieces. Interestingly enough some of their comments are as long as short essays.

Greatest attack value is the result of a computation that decides which attack would deal the most damage to the player. In order not to make the game unplayable the game didn't chose the strongest attack always but toned it done.

Data driven coding approach means that you don't hard code values but rather make it so that it is much easily changeable. This allows non coders to tweak the values and makes it easier to work.

The crunch refers to the developers working extremely long hours without breaks. In the book it is said that some of this crunch time was self imposed by the devs themselves but the no one said no. In hind sight they admit that they should probably have stopped them due to burnout and demotivation.

## Week 12

Kazemi's main argument in regarding the Canadian feel is based on the different idealogies United States and Canada has towards their citizens. US tries to promote the "melting pot" style of cultural style in which regardless of your past you become American which means a mixture of what exists in the US vs. the Canadian way of thinking that is diversity of nations which means that you can come to Canada and still live representing your own nation bascially creating a society where different nationalities live together. Jagged Alliance games takes a "diverse nations approach".

The game definitely did not have a goal of feeling "realistic" in a sense of feeling like a simulation. Instead of focusing on the moment to moment experience of fighting (firing a gun, reloding a gun, recoil etc...) the game tried to evoke the emotions of the mercenary life.

One of the main differences is the accesibilty to computers and as an extention accesiblity to video games. The implication of this change was in the way games were sold. It became harder and harder to compete for the limited shelf space that was now very valuable in mass markets. (Wallmart)  Because of this competition many of the small to mid sized development companies had to shut down.

## Week 11

Darius Kazemi states that  his main inspiration comes for writing Jagged Alliance 2 comes from Brendan Keogh's Killing is Harmless which is a critical reading of Spec Ops: The Line. In contrast to Killing is Harmless he doesn't want to create a piece that is apologetic for the game that was created but rather one that dig through the history and the development process of the piece in question.

Sir-Tech originally produced and sold luxury spoons. It is important because it clearly shows the deep roots of the whole development/developer history which in the end resulted in Jagged Alliance 2.

The biggest reason why JA2 failed is shown as XCOM beating them to the market. Even though Kazemi claims that JA2 is a superior game in many ways the first movers advantage was strong enough to do JA2 in.

A tactical strategy game in which you control a group of mercenaries against a the Evil Queen Deidranna.

## Week 10

People gamble for many different reasons. I assume the uncertainty gives the whole act a certain degree of excitement. Also the fact that you can gain huge amounts of money in a very short amount of time appeals to our current sense of instant gratification.

Randomness has no structure to it but a chance operation has constraints that guide the results into a desired range.

Pseudorandomness is usually created from a seed. This means that even though the results look completely random when we have access to the seed we can replicate the randomness. True randomness can be generated from external sources such as background radiation and white noise.

## Week 7

It is a magnetic core memory which were the predecessors of the Random Access Memories we use in this day and age. Electricity and magnetism is used to flip and store certain activated bits. The relevance of this picture to 10Print I feel is somewhat visual. The actual structure of the apparatus reminds me of the mazes that 10Print creates.

This picture discusses the difference between 2D and 1D. The picture shows a single dimensional grid and obviously shows what would be missing from the experience. It would be interesting to see a 10Print code that creates a maze that exists in 3D.

Both needle craft and coding has lots of pattern repetation. The way I see coding is just repeating patterns. Create blocks of stuff to do ( like a pattern in a shirt) repeat them a lot using loops. ( just use the pattern to weave the sweatshirt) and use conditionals to know when to do what (put in the smile mark only in the middle )

> ROBERT: good reflection, I agree about wanting to see a 10PRINT in 3D...

## Week 6
The difference between a unicursal maze and a multicursal maze is the amount of paths they offer. A unicursal maze offers a single path that you can traverse where you do not have a choice in which way to turn. A multicursal maze on the other hand opens up the opportunity for making false turns, dead ends and multiple.

The first time the mechanical mouse wanders randomly using powered by magnets until it finds the exit. However the second time it completes the maze without any blunders because the first run recorded in a system of electronic relays that switch positions when the mouses whiskers touch the corresponding walls. 

While reading the chapter the differences between a multicursal maze and a unicursal maze reminded me the differences in a linear storyine vs a branching storyline. In a linear story there is no decisions for the player to make  vs a branching storyline some choices of the player affects the path. A maze can be another representation style for this.

## Week 4
The text compares porting a piece of code to translating a poem. It is very important to decide which aspects of the original piece of code the “porter / translator” decides to preserve as retaining all the  aspects might not always be an available option due to hardware and software limitations. A good port in game development aspect would be one that tries to make use of what is available in the newer systems to recreate the experience as a whole. This does not mean everything should be kept identical, as seen in the examples given in the text, in order to keep a similar maze the authors of 10print use different characters to create 10print in Apple II. The reason behind changing the ascii characters is that it had a different mapping for characters. The result of this is a maze that looks different and a line of code that is less elegant than the original.

Esoteric programming languages plainly exist to display the visual appeal of code and sometimes to push the limits of what you can do with coding.

## Week 3
Emulators act as an additional layer on the used hardware. Even though they provide a qucik and dirty way to test varied hardware settings on any setup there are some obvious limitations. Even though the emulator will try to act like the desired machine the hardware it runs on can be the bottleneck and affect them.

15.5 In my mind is inferior to the original 10print maze builder. The main reason for that is the fact that the code (10 PRINT CHR$(181+(INT(RND(1)+.5)*3)+(INT(RND(1)+.5))); : GOTO 10)  lacks the grace the main 10print code has. As also being stated in the text itself, I think  having corridors and walls of different width creates a visually inferior and less clean maze.

The last part about the random sounds shows how much easier it is for Commodore 64 BASIC to work on graphic, rather than musical, elements.

> good response, though I wish you expanded a bit more on what makes it harder to work on audio elements vs. graphics elements

## Week 2
The 10 is there to represent the line number. Back in the day while writing code you would give numbers to your own lines. The reason these numbers start from ten and increment in tens as well is because it allows adding more code between the lines later down the pipeline. We do not use similar code practices as most languages are designed to streamline the experience and allow for easier workflows.
The code prints a randomized combination of forward slash and backward slash (/ and \) which visually creates a maze like looking image.The random function returns a value between 0 and 1 which will be rounded up or down. The rounded number will be determine whether 205.5 resolves into the character value for backslash or forward slash.

Platform studies are more related to the specific hardware whereas software studies is more broad and tackles the cultural and conceptual problems relating to coding. I believe platform studies can be very relevant to games as I assume games have to be tailored to the specific hardware they are going to run on. (PS4 vs XBOXone vs PC)

> Good reflection. Current-gen consoles almost have rough parity with PCs, so there's much less work to optimize, vs. last gen consoles were like PCs from 2004. Deep technical optimization is probably more of a "mobile" platform concern, mostly in iOS. (People often give up on Android because there are 1000 different Android phones, widespread fragmentation, impossible to account for)

## Week 01

I had no idea that jobs such as Release Engineer or Monetization Designer existed. With the recent controversies in the past years I definitely was thinking that huge legal components had to be involved in bigger gaming components. The creative director seems like the captain of the ship, guiding the direction of the game. It would probably be a great profession to have but I assume it also comes with a huge amount of stress. The worst job would definitely be the release engineer; the guy who everyone hates and just keeps pushing you to ACTUALLY do your job.

Game development means transferring ideas into concrete experiences. I think one of the most important skills that a game developer can have would be to replicate the idea in the game. I want the lights to look realistic, now how do I fix my shaders to achieve that goal.

> ROBERT: release engineer would also help with source control stuff too; producers and programmers would probably appreciate their contributions the most. I think you're on the right track with your definition of game development, but I think "replicate" is the wrong word to use. Games and ideas ALWAYS change as your develop them... that's why it's called "development."