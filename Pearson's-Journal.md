<h2> Week 1 </h2>
<h3> The Door Problem </h3>
The “Door Problem” we see today is one of the problems commonly encountered in game development.  However, I believe this is merely an illustration of part of the larger problem that we see throughout our daily lives.  Although this problem exists in game design, its logic and thought process can be applied outside of the game design industry as well.  The problem describes, in a nutshell, the diversification of different roles.  These roles are assigned to specific people responsible for each aspect of development.  
I found the role of the release engineer to be the most interesting because if the release engineer doesn't get what he wants, the rest of the people are irrelevant to the end product.  

To me, game development is the process that encompasses the making of a game in its entirety.  The key difference can be illustrated by the following: game development includes game design, but not vice versa.  One cannot develop a game without first designing a game, however, one can definitely design a game without having to develop it.  By this, I mean the design aspect of it is merely the planning, while, the development must include the planning.  Game development involves all aspects of game design, as well as the physical aspects of the actual development of the game.  By this, I mean the sound, coding, and story writing.  I believe these are the core of game development.  

The skills required to become a game developer are just practice with using different programs and tools to help design and create a game.  This requires patience and perseverance obviously, and is akin to playing music.  With music, one must constantly review and revise a specific part of each song for it to sound good.   Each bar must be dissected to perfection, properly enunciated with dynamics and tone.  In this way, game development can be likened to perfecting a song.  If a part of the code doesn’t work, the song doesn’t sound good.  One must go back to that particular line of the code and fix it so the code can ring with the proper tone.

> ROBERT: The Release Engineer, I think, doesn't actually have that much directoral power. I think you're imagining more like the Producer or Product Owner roles, which are less technical and more leadership oriented. Good analogy to music, which begs another question -- is music really a form of engineering as you suggest? Everyone would agree that pop music is engineered, but who engineered folk music? etc.

<h2> Week 2 </h2>

“However, whether the program is numbered 8 or 10, the use of a number greater than 0 always signals that 10 PRINT (or 8 PRINT) is, like Barthes’s“work,”“a fragment of substance,” partial with potential for more to be inserted and with the potential to be extended (Barthes 1977, 142).”

I really liked this quote because I thought it showcased the symbolic meaning of the words “10” “print”.

Moving on to the introduction, the function “10” determines the starting line, leaving space for more lines to insert later.  In the case that something unforeseen occurs, additional code can be implemented.

The 10 PRINT code generates a random number sequence to depict ╲ or ╱ in a maze pattern, and repeats it indefinitely.  Software studies versus platform studies mainly differ in the terms of software versus hardware.  In developing games, I believe we will be focusing on the software aspect involving coding and manipulation of the Unity Engine interface.

The space in "10 print" is an arbitrary "block" of space that allows programmers to read the code more easily.  It is irrelevant to the computer whether the space exists or not.

> Good reflection... Sadly, we won't be reading much Barthes in this class.

<h2> Week 3 </h2>

Emulators for the commodore 64 are extremely advantageous to have, as they currently cost nothing to download an implement as viable software.  An emulator can run BASIC programs, however there are differences in the physical layout of the keyboard and character functions.  Although it is possible to map out the keys to a modern keyboard, this takes a lot of effort and takes time and effort to figure out.  In addition emulators draw pixels that are crisper than the ones drawn by a physical commodore 64.  

In the figure 15.5, since the lines (top, bottom, left, right) can be printed up against each other, the variation in the thickness of the walls is noticeable.  It is less clean than the other version seen underneath it, and because of the placement of characters in places not adjacent to each other, it looks less elegant.

The random sound section at the end of the chapter is an application of the RND function combined with the POKE function to generate a random selection of tones with, demonstrating how hard it is to change the method of expression on an old machine, implying a new generation of computers would be needed for extensive complicated coding.

> Good reflection. Some people might disagree with you about the "crispness" of the original C64 vs. C64 emulators. Also note that the authors discuss the elegance on figure 15.5 in terms of the code, and less on the elegance of the image... and I think your reading of the random sound section is a bit off. It is about how working with audio in a textual code form is difficult, less about the age of a machine.

<h2>Week 4</h2>

There are many factors that go into making a good “port”.  Because these factors exist, judging what makes a good port is both difficult, and subjective.  In the text, the act of porting is likened to translation.  Their similarities lie in the priorities that must be organized to properly preserve the original’s meaning.  Whether that meaning is contingent on the meanings, diction, rhyme, or syntax, is left to the translator to decide.  The same can be said of porting a game.  Porting a game is essentially “translating” a game from one platform to another, to reproduce as close of a result as the original.  In translation, meaning and rhyme are the most important to me.  Perhaps is similar with games – however – now it becomes essential to define what constitutes meaning.  

One change authors made to 10Print include the usage of the slash and backslash characters to replace the PETSCII characters, as they aren’t available on the Apple II.  The actual port of the Apple II is noticeably different from the original rendition as well.  In the Apple II port, the characters aren’t exactly diagonal since each Apple II character is 5 pixels wide and 7 pixels tall.  This doesn’t allow for a perfectly diagonal mark in the ported 10Print version.  Because of differences in the language, the Perl port requires a double forward slash to print a single slash character.  To better approximate the characters used in the original, the characters 9585 and 9586 are used instead.  This produces a more mazelike structure more resembling that of the original.  
Esoteric languages are languages invented by programmers that have their own aesthetic properties.  They comment on programming languages themselves.  An example of this includes the language PATH.  Esoteric languages are minimalist and used just for the sake of using them.  They test the limits of programming language design, and are dubbed “minimalist” by Michael Mateas and Nick Montfort.

<h2>Week 5</h2>
<h3>Pitch</h3>
The house is burning and upon waking up, the player realizes the needs to escape.  Staying in the house for longer than 5 minutes will result in death.  After escaping the house, the player must drive to safety.  The player is driving uphill and must dodge obstacles and reach the end of the platform to reach the next stage.  The next stage consists of maneuvering around hazard zones to reach the exit.  Once the player reaches the exit, the game will end.
Mechanical:
An object with collision properties will function as the player.  The player must dodge falling objects inside the house to escape.  The player starts with 100 health.  This may decrease if the player stands too close to hazard areas.  If the player gets hit by anything then a certain amount of health is lost.  If the health decreases to 0 then the player loses.  This happens if the player collides with any object enough times to die.  If the player gets hit by an object, it will disappear after a few seconds and the player may continue after losing health.  A health bar will depict the player’s current health.

<a href="http://imgur.com/2UFYhHZ"><img src="http://i.imgur.com/2UFYhHZ.jpg" title="source: imgur.com" /></a>

<p>edit: new design, idea based off of antechamber</p>

<a href="http://imgur.com/qmkFmVy"><img src="http://i.imgur.com/qmkFmVy.jpg" title="source: imgur.com" /></a>

<h2>Week 6 </h2>
In Unicursal mazes, the space is bounded and there is only one path set to traverse.  Without any decision making in the process of navigating through the maze, there is no thought process required of the player.  They can serve as a peaceful walk allowing emotions and thoughts free reign.  Multicursal mazes have multiple paths one can follow, making one more prone to getting lost as one wanders.  Claude Shannon’s mechanical mouse knew how to navigate the maze via electrical relays underneath the maze.  They record the movement of the mouse by sensing it’s whiskers on the walls of the maze, and after the mouse navigates through the maze the first time, the relays record the correct path, allowing the mouse to successfully reach the end of the maze.  Mazes can become confusing when the approach greater complexity, such as text-based adventure games, which can be considered as textual mazes.  Some of these included the “Mammoth Cave” system where the player was put in a maze with many passages to traverse.  However, it may not always be confusing.  Mazes may signify tranquility, and allow the player peace and quiet time alone.  The player may also experience a calming state of tranquility while letting thoughts roam.

<h2> Week 7 </h2>
It's called a magnetic core memory, which was the predecessors of the RAM we use today.  The magnetic fields changed in a way to store information.  The image resembles the 10 print maze image, and is made of a repetition of patterns.  Figure 30.5 shows the importance of the 2D grid as a defining feature of the program.  The forward and backward slashes need to be connected to form something coherent.  Needlecraft and programming are similar in that they both use pattern repetition.  The pattern repetition may seem insignificant, however it eventually forms a larger picture that can be seen more clearly once the repetition has expressed itself.

> ROBERT: good reflection on the reading and thoughts on coherence and patterns

<h2> Week 8 </h2>
There are many reasons people gamble.  In the 10Print chapter, earlier versions of the origins of the word "Random" meant speed, impulsiveness, and violence.  In a way, these qualities embody parts of human nature that make randomness attractive.  Games of chance are categorized into one of the four fundamental games humans play.  The others include games with imaginative qualities, ones of disorder and chaos, as well as games of skill.  With "randomness" being associated with the word "alea," randomness negates the results of hard work, patience, and experience.  

Attractiveness to randomness stems from uncertainty.  Uncertainty is the variable that determines change in life.  Perhaps by welcoming it via games of chance expressing random variables is more attractive to those who are more inclined.

A chance operation is a result of randomness.  It is one operation in which there is uncertainty, which is "necessary for every statistical endeavor".   True randomness is difficult to achieve because of the way a function produces random numbers.  If randomness is generated with a function, then it can only achieve pseudo-randomness.  For example, if the middle square method was used, it would be able to produce a seemingly random number from the square of the middle digits and another squaring; yet if the method was used for a prolonged amount of times, it would be pseudo-random because it was generated from a function. Eventually, its statistical patterns would differ from the results of those of true randomness.

<h2> Week 12 </h2>

After reading various other books, Kazemi was inspired to write a book that was different, one that would deal with the story and the systems behind a game.  And the game Kazemi chose was Jagged Alliance 2, at the time, a relatively unknown.  He belives that Jagged Alliance 2 deserves more than what it got, and this only happened because XCom was released first, stealing the spotlight.

Sir-tech started with Robert Woodhead, a programmer who liked to develop his own programs, but lacked a sense of business; hence the partnership between Sir-tech.  They went to a show with the two games Woodhead coded at the time, and the company was formed.  Kazemi joined 6 months later.

Jagged Alliance 1 failed because XCom was released a few months prior to Jagged Alliance's release.  They were both in the same type of genre, which allowed XCom to get the jump on Jagged Alliance, impacting sales tremendously.

Jagged Alliance 2 is a top-down game that utilizes 4 layers of management/play in a turn based system.  The laptop layer and the strategy layer control resources, economics, and UI, while the strategy and adventure layers are responsible for other gameplay elements such as planning, exploration, and transition.

<h2> Week 13 </h2>

Kazemi argues that JA1/JA2 feels distinctly "Canadian"... how, and why?
based on Kazemi's discussion of realism, do you think was JA1/JA2 "realistic"? why or why not?
according to Kazemi, what are the differences between the game industry in 1990s, and the game industry in 2000s? how did that affect the games of those eras?

America is a melting pot of different cultures, while Canada is a mix of ingredients with each still retaining its distinct flavor.  XCom being an American game, is representative of this.  XCom is a bland mix of white characters with slightly varying personalities and characteristics, yet not quite enough to tell them apart from each other.  As a country that welcomes all others yet allows each individual to retain their heritage, culture, and background, JA1/JA2 feels distinctly Canadian because each character has a backstory from a variety of different backgrounds and has a distinct personality.  
I think JA1/JA2 was realistic in the way that it tried to portray death in a real manner by having birds eat away at the bodies rather than simply having dead bodies disappear.  However, this leads to the next point, which is that the graphics capabilities have improved to such a degree in the 2000's that game developers had to make a choice between realism and keeping the game within their economic capability to develop.  More advanced art meant more memory, size, and time to produce as well.  In this way, the more trivial things such as birds eating at a carcass become harder to retain as subsequent games are made.

<h2> Week 14 </h2>

Comments were used in JA2 to denote aspects of code that the programmer was unsure of.  If there was uncertainty regarding what the specific script or line of code did, then that section would be commented out.  Comments were also used to describe each aspect of code to make it easier for other developers and coders to read.  Besides helping with readability, comments are also useful when editing or rewriting a similar mechanic that needs certain aspects from a particular section of code.

Greatest attack value algorithm:

First the target is determined to be an object to attack or an object to ignore based on its state.  Then the minimum points required to shoot at the target is determined, along with the chance to get through the opponent's cover.  If the required amount of points is not met, then the target is ignored.  Next, the minimum shooting cost is calculated, along with various aiming speeds.  Then the hit rate is calculated, which causes the target to be ignored if the hit rate is 0.  The last aspect is the threat variable.  If the opponent is considered to be dangerous, then calculate the chance to scare him off, taking into account his cover, and threat percentage.  If the enemy satisfies all of these requirements, then the enemy shows up as a target and the threat value of the target is compared to the previous highest threat value.  The main question is how dangerous is this guy, and the way it answers this, is to break down the individual components of what makes this opponent an enemy, taking into consideration weapons, armor, cover, location, etc. to calculate the overall threat value.

A data-driven approach is a method of tweaking and fixing numbers to tune how smoothly the game runs.  This is akin to changing the numbers in the inspector tab of Unity.  An example of this would be changing the player move speed from 10 to 20 and seeing how this affects the actions in game.  This helps speed up the development process greatly because it makes compiling the code every time a change is made unnecessary.  

Crunch happens when the development team is behind and have to work extra hours on weekends and weeknights to finish up their work.  It is defined as working above a 40 hour workweek.  It's unpaid, and people may work as much as 60 hours per week.  Regarding the development of Jagged Alliance 2, when it came to crunch time, developers were unhappy with the extra amount of work they had to put in, and wrote up a list of concerns, which were made known to Ian Currie, and were able to bargain for better working conditions.