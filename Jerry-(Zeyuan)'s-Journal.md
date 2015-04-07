##Contents
- [Week 01](#week-01)
- [Week 02](#week-02)
- [Week 03](#week-03)
- [Week 04](#week-04)
- [Week 05](#week-05)
- [week 06](#week-06)
- [week 07](#week-07)
- [Week 08](#week-08)

##Week 01
> First, read Liz England's "The Door Problem" -- are there any dev roles listed there that surprised you? Which sounds the best, and which sounds the worst to you? etc.

A big surprise for me is the Monetization Designer role. I used to think monetization is a part of Publisher’s job description, and this will not involve serious design work because the traditional monetization is well-established: generate revenue by selling the digital copies. However, with the appearance of Free-To-Play games and popularity of in-game transactions, monetization designer is probably greatly needed because of the change of the business model. Free-to-play games no longer generate revenue by selling the digital copies, but instead, relying on in-game purchase. This requires serious design work. On one hand, what part of game is purchasable and in what kind, like “open the door” in Liz England’s “The Door Problem”; On the other hand, whether the purchasable part will have negative impact on the game experience. The latter is especially important for game with competitive nature, like MOBA. Monetization designer should ensure that besides revenue generation, no player can gain distinct amount of advantage over the other players by spending huge amount of money for in-game item or character purchase (i.e. you cannot open the door without paying the money). In terms of other roles, QA Tester is probably the best and the worst role for me at the same time. The best part is they have earliest access to the game, and they are involved with the game development by actually playing the game. However, this is also the worst part. They need to play the game thoroughly and critically. They need to find out the logic errors which are subtle but great important for a positive user experience. For example, if a door can only be entered via walking not running, the player may rate their game experience negatively, and QA Testers are there to sure that this is not happening, which may require fair amount of time and effort to thoroughly test. 

> Define "game development"! what does it involve doing? What disciplines or skills do you need to practice to be a game developer? Is it easy or hard, and why? How is game development different from game design?

“Game development” is a process of creating games. This can be broken into two parts: design & development. During the design phase, I need to have an idea about what information I try to convey to the player, and what experience that I hope the player acquire. With this in mind, I need to come up with rules about the game: rules about world in game, and how the player interactive with the world. Development phase is then make all the ideas and rules come to real. This largely involves art design, animation, sound, light, level design, AI design, system design. This is the phase where all the practical work (like coding) is done. In other words, game design tells what direction that development should work towards, and game development provides feedback about what game design can be further improved. In terms of becoming a game developer, AI and system design are relative easy for me because I have computer science background, and both parts are programming heavy. However, level design, art design, animation, sound, light are much harder because those are on the art side of game development and they are involve plenty of skills that I have not acquired, like drawing, modelling. 

> ROBERT: good reflection on monetization and QA roles... I hope you step out of your comfort zone and try to do a lot of art and design in this class!

##Week 02

>JOURNAL: read 10PRINT ch. 10 (PDF available at 10print.org) and answer the following:

>what is the function of the "10" in the 10PRINT code, why is it there? why do we NOT use similar practices today?
>summarize briefly how the 10PRINT line of code works, in 1-2 sentences. why is the random function doing? why is the number 205.5 in there?
>what is the difference between software studies and platform studies? is this relevant to game development? why or why not?


10PRINT code runs indefinitely and generates a maze until it is interrupted. “10” is the line number. It used in combination with the GOTO sentence. GOTO tells the computer to rerun the line of code at the line 10. Line number used here mainly because of the constraint of hardware.. Commodore 64 uses a line editor and does not offer access to a scrolling full-screen editor. Using line number allows additional lines to be inserted more easily if the modification of the program is needed. This is not the case for modern program development, because we have powerful editors that are scrollable with multiple line presented within one screen. random function with seed one generates either one or zero with equal probability.  Combined with 205.5, 205.5 + rand(1) will generate number 205 or 206 with equal probability, which are PETSCII values corresponding to ‘\’ and ‘/’ respectively. 

The major difference between software studies and hardware studies is the level of scope. Software studies focuses on the study of code in general from consideration and reading of code to the culture that code represents. However, the hardware studies more focuses on the hardware level, and tries to understand the platform on which code runs. Both studies are very important game development. Software studies and hardware studies combined together allow game developers to understand what software design pattern is the most efficient way to build games for a specific platform. 

> Good reflection. But remember they called it "platform studies", not "hardware studies." They are still interested in code and the user experience of using a particular device, not just the hardware capabilities.

##Week 03

> read 10PRINT ch. 15. 
> the text argues that a Commodore 64 emulator has certain limitations vs. an actual Commodore 64 machine... what are those limitations? are they based in hardware or software? is the 10PRINT variant in figure 15.5 a better or a worse version of 10PRINT? why? what is the point of the "random sound" section at the end of the chapter? 

There are two hardware limitations of Commodore 64 emulator. First due to the difference of keyboards. The modern PC keyboard does not match with the Commodore 64 keys. Second is the graphic display. The pixels displayed on modern PC monitor is overly crisp when compared to those displayed on TV during the early days. When we try out different variations of 10PRINT, we may face tradeoff. For example, we can try different characters as walls to construct our Maze, like figure 15.5. However, since the characters used in figure 15.5 are not place adjacent to one another in the PETSCII character set, one cannot use single base value plus an offset in the program, which leads to the loss of elegancy. Tryout variations of 10PRINT not only restricts to different characters but also the general format. For example, at the end of chapter, the author try to expand the 10PRINT into randomized tones generators. However, this attempt is not quite successful because we need to add more code blocks to the 10PRINT in order to achieve similar functionality in music as 10PRINT does in graphics. Thus, “random sound” section shows that the limitation of 10PRINT or Commodore 64 BASIC in general: it is easier for Commodore 64 to work on graphic elements than on musical elements. 

> Good response and discussion of the text

##Week 04
In general, “good” port in game development requires the preservation of the game’s essential properties. This may include the game’s interface, usability, gameplay, aesthetic design, the underlying algorithms. One of the 10PRINT ports is on Apple II. One of the adjustments the author made specifically for Apple II is the characters that are used to construct the maze walls. Since Apple II does not support PETSCII, the diagonal-line characters are no longer available. Thus, the author have to use slash and backslash characters instead. Also, since the codes for those characters are not adjacent, the author cannot use the original structure for this port.  An esoteric programming language means the programming language that does not follow the existing convention. For example, some language like Brainfuck follows syntactic minimalism, which is not common for “normal” programming language. Some language code layout itself represents certain meaning. For example, Piet uses a two-dimensional space to hold a program’s instructions. 

##Week 05

>### JOURNAL
- post a 2 sentence pitch (see below for format) + 1 paragraph description of the player's critical path
- post an image (take a photo with your phone, etc.) of your PAPER SKETCH

A research facility is about to explode in 5 minutes. You goal is to save all the scientists who are trapped inside the research facility. In order to so, you need to find all the scientists, avoid being hurt by fire, explosion, and find the keys to unlock certain doors. 

Critical path of this game is shaped by the structure of the facility. Ideally, player need to fully explore the building in order to find all the scientists and at the same time, figure out the right path to get out of the building.

![](https://dl.dropboxusercontent.com/u/12912630/gamedevelopmentnyu/HW5/IMG_20150303_205143.jpg)

##Week 06
 Unicursal and multicursal maze are two different mazes in terms of structures. Unicursal maze features single path and multicursal maze features branching-path structures. Claude Shannon’s mechanical mouse itself is very simple: it contains a magnet bar inside and copper-wire whiskers. However, this mouse is guided by a system of electronic relays that switch positions when the mouse’s whiskers touch corresponding walls in the maze above. At the first time, the mechanical mouse blunders randomly, propelled by its magnet, flipping the relays underneath whenever it encountered a passage.The second time, since the relays underneath records the correct route, the mouse will go through maze easily. Beyond the confusion, maze-like structure can also signify decoration. For example, Hedge mazes afford decoration in a garden.

##Week 07
### READING / JOURNAL: read first half of 10PRINT ch. 30, pg 64-77 (78-91 in PDF)
write 100+ word journal that answers:
- what does figure 30.4 depict, and why did they include it here?
- what point are they trying to make with figure 30.5? do you agree?
- how are needlecraft and computer programming similar? in what ways?

figure 30.4 depicts a grid of ferrite rings called core memory, which shows that the grid is essential to the design of the computer. This point is further established in figure 30.5. Without semicolon, the output does not form a maze and the vibrant patterns that encourages our eyes to dance across the screen is not established. I agree with the point mainly because the pattern of the maze cannot be well observed if the 10Print without semicolon. Needlecraft and computer programming are similar in the sense that they are both about procedure. Needlecraft requires certain procedure to craft a piece and programming requires certain procedure (ie syntax and algorithm) to construct a program.

> ROBERT: good reflection on reading, especially similarity between needlecraft and programming

##Week 08
### READ: first 14 pages of 10PRINT ch. 40, answer journal questions
- read 10PRINT ch. 40, "RANDOMNESS", pg 133-147 (PDF page) or pg 119-133 (printed page number)
* This chapter suggests a few reasons as to why people gamble. What are those reasons?
* What's the difference between randomness vs. a "chance operation"?
* Why is "true randomness" difficult to achieve?

In general, people gamble because they enjoy the uncertainty - "Fortunes rise and fall in the blink of an eye". In other words, people can get involved with the masochistic interplay between pleasure and pain. In addition, people can feel a monumental compression of time: a hundred lives in one. Randomness is the true form of uncertainty. chance operation looks a lot like randomness but it involves with cosmological indeterminacy. "True randomness" is difficult to tell because one can hardly tell that certain randomness is created by "true randomness" or by "chance operation".
###### _Many thanks to Matthew for his inspiration of journal page structure_