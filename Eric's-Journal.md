Week 1: "The Door Problem"

I'm surprised at myself that the main role to cause me surprise was that the Sound Designer and Audio Engineer are two separate people. I don't know why, but I'd always thought they would be just one guy. I'm also still not entirely sure what a UI Designer does. Having done some Level Design now, I think Level Design and Writing are my two favorites.
Game Development is and iterative process in which a group of people, or a very ambitious single person, compile together assets to build a game. I think that the best game developer would be someone well rounded, someone who can fill almost any of the roles. Ideally, however, in a pair of designers, just based on the number of jobs revolving around each, an art specialist, and a programming specialist would be ideal--so long as each knew design.
Development is hard. It require people to work together in order to solve seemingly meaningless tasks, like creating opening doors--that are actually essential to the game. Development is a process, design is the job.

> ROBERT: there will be very little room for game writing in this class, unfortunately... I recommend taking a class with Clara Fernandez-Vara if you're interested in exploring narrative and text. Also, google "UI designer"?

Week 2: "10 Print: Introduction"

The 10 is the line number. In Commodore 64 Basic, it was convenient to write code on lines in increments of 10, because it was very difficult to insert new lines of code if needed. We don't need to do this today because we can very easily add a line of code where a free line hadn't previously been accounted for.
The 10Print code randomly generates mazes. 205.5 and the random function work together in order to create random selections of the characters '/' and '\'. In Basic, 205 creates the character '\' and 206, '/'. The system dealt with integers for the characters, so when the random (1) function is added to 205.5, the system will round the number to the lower integer creating an endless stream of 205's and 206's.
Software studies examines code on a higher level. It looks at the creation of software, and focuses only on the code. Platform studies examines lower level code. It looks at the hardware on which the code will run, and how software interacts with that hardware. As developers, both are important to us. We must both be code literate, and understand how 'expensive' certain code is on our systems.

> Good reflection. Keep doing the reading!!!

Week 3: "10 Print: Rem Variations in Basic"

"10 Print" argues that the Commodore 64 emulators have noticeable shortcomings, when assessed against the orginal device. These shortcomings are, however, not software problems, as modern computers should be capable of the processing of older iterations. The problems are associated with hardware, and are not necessarily problems insofar as they cannot run programs, they are problems of portrayal. The Commodore 64 is not well portrayed by modern computers. The keyboard layout and graphics where different, and the monitors were much, much older, and would portray differently on old TV's than they would on modern LCD's.
The author argues that the maze developed in figure 15.5 is not a great model because it lacks elegance and simplicity. I would argue the same, and that it is inherently worse than the original 10 Print code because the maze turns out a bit less readable.
The point of the Random Sounds section was to portray the limitations of the Commodore 64, its limitations and problems. It highlights the shortcomings of the device. Moving from just one line of code to produce a random maze, to six lines is a big jump.

> Good reflection. I wish you expanded a bit more on what the shortcomings of working with audio were, to be a bit more specific in referencing the text.

Week 4: "REM Ports to Other Platforms"

In my own experience, I've mostly played console to computer ports. The main thing that made those games good in their port counterparts was how closely the computer game was able to replicated the original console game. Crucial in this simulation is a similar interface.
In Perl and Javascript, the 205.5 is replaced with the actual characters "/" and "\". Though, the newer languages, since they use "\n" to tell the computer to print on a new line, the character "\" must be input as "\\". Unlike on the Commodore BASIC, characters are not accessible through number values, because the computer can read the character as itself. As such, the languages must simply remember the two characters which randomly print, in the case of 10 print. 
Esoteric programming languages help us critically think about code in of itself. It removes the inherent efficiency we use code for, and instead makes us think about the code itself--sort of like meta-code.

Week 5:

Pitch: Save the Earth from falling into the sun! The planets are in the wrong order, so they're falling into the sun! Put them back into the right order to save the Earth!

Critical Path: The player is a floating box, and can see the sun, and the plants revolving around it. The player will notice the semi-transparent, colored rings, each with a planet following it's path around the sun. The player will notice that the colors of the rings donot currently correspond with the planets' colors, but rather with the colors of different planets. The player will then fly towards one of the planets where text telling the player how to move the planets will appear. As the planets become put in the right order, the text will change to reflect the level of danger each planet faces until all the planets are in the right order.

Week 6/7:

1. A unicursal maze has the player, or extremely lost person, move along one single path, never deviating, such that the player (or lost person) has no choices to make. A multicursal maze, on the other hand, has wrong turns, "deviations" along which the player may find themselves in a dead end, stuck, and even more lost than the last person in this comparison!
2. The first time the mouse goes through the maze, wrong turns are marked underneath with magnets, which a magnet within the mouse itself trips into place. After "blundering" through the maze the first time around, the second time, all of the magnets are tripped, and the mouse 'knows' the correct course through.
3. Yes. 10 Print, for instance, doesn't represent confusion, rather, quite the opposite. 10 Print represents the elegance and simplicity of design.

Week 9: Instantiation

Figure 30.4 depicts early core memory storage. It reminds me of binary, the way that the cores were each set to "clockwise or counter-clockwise. This two-dimensionality is essential to 10PRINT. If not for it, the code would not spawn to the edge of the screen as it does.
30.5 describes what would happen were that two dimensional nature of the code removed. They simulate it by removing the semicolon at the end of 10PRINT. Without that semicolon, the 10PRINT generator spawns each \ / on a separate line.
Needlecraft is similar to 10PRINT in it's systematic methodology of defining and replicating patterns. There are essential steps to follow when needleworking in order to create the pattern desired, just as in code. Slight deviations can cause great mishap.

> ROBERT: good reflection, especially on how small bugs affect both needleworking and coding

Week 10: Randomness:

10-PRINT suggests that there is a sort of allure of randomness, especially in our play. The author explains this as that our interest in randomness "rests in uncertainty". In a gambling game, you can never "solve" it. There isn't the same kind of skill as in chess--it makes winning and losing more thrilling.
True randomness is a very, very impossible thing for our computers to achieve on their own. As such, the randomness on our computers are essentially "rigged". So since they are instead a large table of random numbers. But randomness feels weird. In our games, randomness is bounded in order to make it feel better, presenting order to randomness. The author refers to bounded randomness as chance operation.
Computers are "deterministic" in the way that they process data. As such, the numbers it produces must derive from something, making it inherently not random.

Week 11?: Kazemi, Jagged Alliance 2

Kazemi is writing about Jagged Alliance 2 for two big reasons. For one, like anyone else, he wants to gush about his favorite thing for a couple hundred pages. But for real, he wanted to talk about the developers' narrative in designing Jagged Alliance 2, to talk about the systems, the consoles, the actual experience in the trenches of game development.
Sirotek started as a souvenir spoon company. In order to calculate shipments and the like, Sirotek decided to invest in a computer, the Apple II, and hired a programmer, Robert Woodhead. Since his father was a friend of the owners, Sirotek (the guy) let Woodhead use the computer after hours for recreational coding, in which time Woodhead developed numerous games. On this, one of Woodheads games caught the attention of Sirotek's sons, Sirotek, and Sirotek, and the three of them went on to found Sir-Tek, which would create Jagged Alliance.
Jagged Alliance 1 was released soon before X-Com, which, though the Sir-Tek team thought it inferior, outshone it.
In a top-down view of a land called Arluco, you play as Enrico Chicaldori, contracted by the dethroned ruler to depose the incumbent, despotic Queen Deidrana.

Week 12?: Chapter & Mercs

Jagged Alliance contains references to sexism, xenophobia, torture, child abuse, racism--it discusses lots of stuff. This pluralism "mirrors the Canadian value of multiculturalism". Which he argues that American games do not share, with their "brand of globetrotting, gun-toting, justice-dispensing" gameplay.
The mercenaries in Jagged Alliance "ignore issues of social justice, seeking only to get a paycheck for putting a bullet in the queen's head". Kazemi argues that this reflects real life mercenaries more than the "justice-dispensing" American portrayals. Kazemi calls real mercs "terrifying" rather than "swashbuckling scoundrels".
Development culture has changed. We've moved from games made in our buddy's basement, to games made a huge multi-million dollar studios. In the end, these studios now report to a board of directors, and like any other company, the board wants high profit margins, which means more games, which means less content, so no more Jagged Alliance.

Week 14: Code and Beyond things

The comments in the JA2 code are remains of the "larger organizing principle of the code". They're "leftover" parts from the conversion of the Deadly Games AI.
First the attack determines if the AI is alive, on a mission, or idle--then it determines what side they're on, if they're a friendly or not, and then if the AI can even be shot, because they're in the right place. Then, the AI determines how much damage it could do to each, and attacks the one with the highest return.
The coders develop the means for the designers to tweak and design. They make the parameters of the "design mechanics". It allows the designers to easily make the game fun, using these prebuilt parameters.
Crunch is when a company's design-slaves have to work 40+ hours a week because the game needs to be released soon. It's unpaid, and has become extremely common. JA2 was crunched because Sir-Tech was in danger of closing, the US branch had already shut down, five months before the game was finished.




