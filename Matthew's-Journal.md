![hot jifs in your area](https://i.imgur.com/oXxTj5g.gif)
##Table of Contents
- [Week 1 - 2/02](#week-1-journal)
- [Week 2 - 2/09](#week-2-journal---10print---ch10)
- [Week 3 - 2/16](#week-3-journal---10print---ch15)
- [Week 4 - 2/23](#week-4-journal---10print---ch25)
- [Week 5 - 3/2](#golf-with-bulls)
- [Week 7 - 3/16](#week-7-journal---10print---ch20)
- [Week 9 - 3/30](#week-9-journal---10print---ch30)
- [Week 12 - 3/30](#week-12-journal---ja2)


## Week 12 Journal - JA2
> - Kazemi argues that JA1/JA2 feels distinctly "Canadian"... how, and why?
> - based on Kazemi's discussion of realism, do you think was JA1/JA2 "realistic"? why or why not?
> - according to Kazemi, what are the differences between the game industry in 1990s, and the game industry in 2000s? how did that affect the games of those eras?

### Multiculturalism
Kazemi remarks on the Canadian concept of “multiculturalism” which contrasts against the American “melting pot”. Whereas the cultural melting pot of America assimilates all who enter, Canadian multiculturalism encourages individuality.

### Realism
After JA1 appealed to gun enthusiasts, the team tried to make guns more realistic. However the team were still making a Computer RPG game that needed progression. As such, the gun numbers are partially realistic based on literary research, but they went through a “pass to make the progression better (45, eBook).” They lament that this realism is similar to the realism of Solider of Fortune literature and *80s Action* such as *MacGyver*.

### The Industry
Graphics. Graphics changed. Because players demanded (economic definition) higher fidelity graphics the kind of world building details (like including buzzards) that were once feasible for someone to spend a day drawing then coding up and throwing in were now massive endeavors requiring perhaps 2 weeks. 

## Week 9 Journal - 10PRINT - ch30
> - what does figure 30.4 depict, and why did they include it here?
> - what point are they trying to make with figure 30.5? do you agree?
> - how are needlecraft and computer programming similar? in what ways?

Figure 30.4 depicts *Magnetic Core Memory*, one of the earliest forms of Random Access Memory (RAM). *Magnetic Core Memory* uses ferrite rings that can either be charged clockwise or counterclockwise, enabling a single bit of storage. *Magnetic Core Memory* was later used in the US Military’s *Project SAGE* computer(s). The authors were trying to highlight how the rings could look similar to the 10PRINT maze.

Figure 30.5 shows a 1D maze. By removing the semicolon from `10 PRINT CHR$(205.5+RND(1)); : GOTO 10`, the code now renders each character on its own line, destroying the illusion of the 2D maze.

Hah, that’s really interesting actually. To describe tessellated patterns in *The Young Ladies’ journal Complete guide to the work-table*, use descriptions of transforms and instruction loops. Once again, considering that code simply exists to make the lives of humans writing instructions easier, the existence of such precise loom instructions that much more reasonable. Computer code is simply a descendent from a long line of language used to convey precise instructions. Heck, even punchcards came from looms.

> ROBERT: good reflection on the reading, I wish your talked more about 1D vs. 2D maze aesthetics though... good observations on "transforms and instruction loops"

## Week 7 Journal - 10Print - ch20

A _unicursal_ maze has only one path. There are no forks, not loops, only a single unbroken path to follow with no wrong answers as there aren’t any choices.

By contrast, a _multicursal_ maze has many forks that may or may not lead to an exit. There can also be multiple exits or paths to the exit (or center).

For Claude Shannon’s mouse “Theseus”, from what I understand it first roams the maze using its ‘electronic whiskers’ it activates various switches underneath the board of the maze. On its second runthrough, the switches are all set to the correct path as the mouse has run. In essence, the map runs the mouse which only *appears* to run the course.

## Golf-With-Bulls
Midterm for OART-Game Development: Team Studio

**Puzzle game where you bait bulls into a soccer goal and you're graded on the number of charge it takes** *(think Spanish bull fighting mixed with golf and without any blood)*.

### Mechanical Details:
You’re in an arena with several bulls (start 1, scale up based on level). You are in third person: WASD to move with relation to the camera and Mouse to look. Space to wave your red flag.  When you wave your red flag, the bulls in arena are enticed by the flag and charge you. When the bull misses, it curves around you and comes to a stop. If you manage to get a bull into the soccer goal, it stops stays in the soccer goal. You win the level when all of the bulls are in the soccer goal.

![Diagram 1](http://i.imgur.com/GLobO5N.jpg)
![Diagram 2](http://i.imgur.com/zrerM5r.jpg)
![Diagram 3](http://i.imgur.com/nqO2edR.jpg)


## Week 4 Journal - 10PRINT - ch25
> - what qualities make for a "good" port in game development?
> - describe one change the authors made to port 10PRINT to a different platform, and why they did that
> - what is an esoteric programming language? why do they exist?

[![Vimeo - Jed’s Other Poem (Beautiful Ground)](https://i.vimeocdn.com/video/62464470.jpg?mw=960&mh=480)
*Vimeo - Jed’s Other Poem (Beautiful Ground)*](https://vimeo.com/4707422)
*A music video written in Applesoft BASIC for the Apple IIe*

### A Good Port
In porting or translating any piece, 10PRINT and Eliot Weinberger (in *Nineteen Ways of Looking at Wang Wei*) argue that the translator’s opinions are reflected onto the completed port. 10PRINT focuses not only on the final output of the various ports in their character rendering, but the appearance of the code required to generate such outputs.

In game development, I would argue that a successful port captures most important aspects - whatever they might be - of the original first, before adapting features of the original to platform specific standards. Certain problems like aesthetics of the original vs capabilities of the new platform or platform interface standards (control schemes, appearance of game interfaces) for instance need to be weighted. Sometimes, making a successful port, as in the case of the recent *Grim Fandango Remastered* (2015) involves porting the actual bugs and glitches of the original to modern platforms. Other times, it involves updating certain aspects of the aesthetics like in the *Halo: Combat Evolved Anniversary* (2011) where while the shaders, textures, and post processing effects are updated to match the expectations of an Xbox 360 game, the original graphics are still accessible as an optional mode.

### *ch-ch-ch-ch-chaaanges*
I’ve seen some diagrams explaining turing machines featuring the infinite tape and the ticker wheel which make a certain level of sense to me, but **PATH** looks almost horrifying. Because generating pseudorandom numbers is typically handled by a special function, it would seem as though though the 10PRINT authors had to create their own pseudorandom function - I’m guessing in the bottom third of the program - in addition to generating the characters - likely in the middle third.

Though the output to the screen would likely be the same, the code itself *almost* recreates the visual complexity of the 10PRINT maze.

### Esoteric Languages
Esoteric Languages aren’t *really* meant to be used extensively, but rather as pieces of art in themselves and in their compilers. Certainly there are some esoteric languages *presumably* meant as jokes like [Brainfuck](https://en.wikipedia.org/wiki/Brainfuck) or [dogescript](https://dogescript.com/) where the goal of the language is to be completly illegible or humorous. However PATH seems almost like an ‘aesthetic’ language where the typography from the code could seem almost artistic in its irregularity. I wouldn’t want to code anything significant in it

*here’s some dogescript*

```dogescript
shh this is dogescript

such goToTheMoon much doge
  very moon is false
  rly doge is 'a doge'
    moon is true
  wow
wow moon
plz goToTheMoon with 'a doge'
```

## Week 3 Journal - 10PRINT - ch15
> - the text argues that a Commodore 64 emulator has certain limitations vs. an actual Commodore 64 machine... what are those limitations? are they based in hardware or software?
> - is the 10PRINT variant in figure 15.5 a better or a worse version of 10PRINT? why?
> - what is the point of the "random sound" section at the end of the chapter? 


### Emulation

![Actually an Apple II Screensaver](http://i.imgur.com/s3SZAbP.gif)
*An Apple II [Emulator **Screensaver**](http://www.jwz.org/xscreensaver)*

The authors of 10PRINT find a few limitations in Commodore64 emulators, though all of them are hardware constraints. Because of the way displays worked at the time, the Commodore64 used *Component Video* where each color is separated to its own channel. This means that instead of the absolutely precise pixels of modern LED screens, pixels can drift and the three channels need to be aligned. In my poking around, I found an [Apple II emulator screensaver](http://www.jwz.org/xscreensaver) that took the distortions to heart and let you fiddle all you want with a simulated RGB signal by separating the channels. However it also lets you load images from your filesystem so it’s not *really* that faithful.

Another problem with emulators, the authors continue, is their *convenience*. By running an emulator inside of a system, you now have the ability to save memory states, and perform all kinds of tasks that would be nearly impossible on physical hardware.

### Variant “FOUR WALLS`

`10 PRINT CHR$(181+(INT(RND(1)+.5)*3)+(INT(RND(1)+.5))); : GOTO 10`
I wouldn’t call it better, but different. The code certainly isn’t prettier as we introduce an extra two `INT` conversions in order to access the different characters, `181`, `182`, `184`, and `185`. The resulting image it generates is also more complex with lines of varying thickness creating a haphazard looking design.

### Random Sound
The random sound section highlights the use of plain memory arrays in Commodore64 BASIC, but the program is really about the sound generation. Because the sounds that the authors chose weren’t in a pattern easily generated by an equation, they filled an array with the elements. The key is that sound generation through code on the Commodore64 isn’t as aesthetically pleasing as the graphical generation. Also that the machine could generate sound through specifying specific frequencies and durations.

> Good discussion and reflection on the text. GIFs are cool.

## Week 2 Journal - 10PRINT - ch10
> - what is the function of the "10" in the 10PRINT code, why is it there? why do we NOT use similar practices today?
> - summarize briefly how the 10PRINT line of code works, in 1-2 sentences. why is the random function doing? why is the number 205.5 in there?
> - what is the difference between software studies and platform studies? is this relevant to game development? why or why not?

When I was first introduced to programming (Java) it was presented to me as a language *for* computers. 10PRINT, in a very interesting way, examines a line of Commodore64 BASIC not as entirely programming but as a piece of culture. For the authors of 10PRINT insist that like languages for interfacing with humans, languages for interfacing with computers too evolve with their culture.

### The `10`
BASIC files let the user designate the line numbers in their code files. Through convention, “is the most conventional starting line number in BASIC ” as defined in the “Commodore 64 User’s Guide” and “in other books and magazines, not only ones for this system (8)”. The 10PRINT authors highlight that this was a programming convention, not some magical attribute of the machines that ran BASIC.
Perhaps this might be almost the same way that indentation has become such a prominent convention in programming that some languages (Python) require it to a religious level.

The programmers of BASIC increment line numbers by 10 to afford the programmer the ability to insert extra lines as programming problems arise. As convent as it may sound to renumber lines, it actually came out of what might sound like the most archaic restriction. Early terminals lack the ability to even *scroll up* or “scrollback”, meaning that what you saw on screen you could edit but nothing more. Each `RETURN` saved the line that disappeared, making it very difficult to go back and easily edit previous lines. Perhaps it might be best to consider these early text editing as directly evolved from typewriters. 

On our modern machines with beautifully complex window systems, we’re not limited to such early visual representations of text files and can perform much more complex text manipulation. Later versions of BASIC didn’t even use user-set line numbers (9).

### `10 PRINT CHR$(205.5+RND(1)); : GOTO 10`
The line `10 PRINT CHR$(205.5+RND(1));` prints to the screen randomly alternating between the characters `/` and `\` to create a pretty maze-like pattern that prints across the screen. The number `205.5` exists as the `RND(float_upperbound)` function gives a float between `0` and the `float_upperbound` while `CHR$(int_asciicharacter)` requires an `int`. Our two characters are conveniently 1 away from each other at `205` and `206` so the program randomly chooses a float between `0` and `1 `to be added to `205.5` which is then truncated by BASIC to an `int` for the `CHR$()` function. The last piece of the program, `GOTO 10` is actually a second line telling the program to loop back to line `10`.

### Software Studies vs. Platform Studies
Whereas Software Studies primarily focus on the form, function, and cultural context of programming, Platform Studies focuses on the hardware, operating system, and other ‘close to the metal’ constraints that factor into programming. Game development does need to factor both sides of programming, but for us, we’ll be living nearly exclusively in the Software Studies realm. We already have a functioning game engine in Unity that handle much of the backend leaving us with the higher-level language C# to handle our scripting. For more intensive development that pushes hardware to the limits, Platform Studies returns when trying to extract all possible performance from a machine.

I presume that at some point, we students in Game Development, will need to consider Platform concerns when performing intensive memory and graphics tasks, but not for a while. 

> Good reflection, and I think you're right, we won't really be thinking about platform concerns that much. The main divisions are between web vs. desktop vs. mobile, for the different userbases and habits rather than the actual hardware differences.

##Week 1 Journal
> First, read Liz England's "The Door Problem" -- are there any dev roles listed there that surprised you? Which sounds the best, and which sounds the worst to you? etc.

> Define "game development"! what does it involve doing? What disciplines or skills do you need to practice to be a game developer? Is it easy or hard, and why? How is game development different from game design?

There's a word that I've started seeing everywhere in job descriptions that perfectly describes how I've *personally* done Game Development.

> "Full Stack"

A full stack developer, to the best of my knowledge, is a person who handles every aspect of the development of an application from the back end engines and servers to front end design to UX and QA testing. Making silly, simple games for classes, for jokes, or for leisure, I take the role of a *Full Stack Developer* where not every aspect of the game design and development might receive the appropriate attention.

[Liz England's](http://www.lizengland.com/blog/2014/04/the-door-problem/) example of how a single aspect of a game — a door — is viewed by the numerous different roles is the opposite of what would be considered a full stack. It's a different direction than what indie developers typically are afforded, that's that's not a bad thing.

I really love assuming the roles (or steps) of **UI Design**, **Designer**, **Gameplay Programmer**, and even a little bit of **PR**. I'm not terribly adept at **Animator**, **Character Artist**, and I'm completely lousy at anything to do with  **Sound Design**, or  **Composing** music.

Separating the development roles such as asset creation and development from the design and planning roles, I can imagine is incredible useful as constraints can set with extreme precision by designers adept at that; leaving the artists and developers to the task of asset generation. From what I can gather, a Game Developer needs to be able to understand not only the need to create a creative piece, but a completable *(within the scope of ability)* product.

> ROBERT: good reflection, be careful with tech industry analogies because it's not always a good fit vs. game industry stuff... also when we start working on projects, I hope you take the opportunity to go out of your comfort zone and try a role you're not experienced at!