##Table of Contents
- [Week 1 - 1/02](#week-1-journal)
- [Week 2 - 1/09](#week-2-journal---10print---ch10)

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