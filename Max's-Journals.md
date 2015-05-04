## Week 1

I did not expect there to be a Release Engineer role on a major game development team, though in hindsight it makes sense, as the release of a game is a significant effort to be undertaken. The exact role of the Systems Designer also surprised me. To me, the most entertaining role would seem to be AI programmer; the need to create behavior that ties the game world together and makes the entities living in it seem believable is an exciting problem. The least interesting to me is PR or Legal, as, although they are important for the success of the game, their creative input into the game is almost non-existent.

Game development as I define it is, in its execution, a creative endeavor in the same class as movies. I say this because both forms can, on the small scale, be a truly artistic form of expression, in which their small group of creators define the work with their own particular styles and methods. On the other end, they can be massive endeavors involving hundreds of people and millions of dollars, and become a product that must be thoroughly designed and focus-tested to ensure its success. Game development can involve any creative discipline you can think of, as this article demonstrates, from a graphic designer to an audio engineer to a programmer. I think more important than having any particular "hard" skill set when working in games is an ability to work with others of such varied skillsets. An effective game developer needs to be able to coordinate with others that he or she may have only the most vague understanding of how their jobs are performed. They need to be able to understand that they are one of many moving pieces in a larger equation; one's voice must work in tandem with all of the others. I think this is a fundamental difference from game design, where at any point perhaps the most useful thing someone can do is be unafraid to voice their unique idea and shake up the plan.

> ROBERT: keep in mind that "release" doesn't just mean the final gold release, it also means the 100 other milestones and iterations before that too! also try to have a bit more appreciation for PR and Legal, which actually have HUGE effects on game directions -- if Legal can't get a song or likeness licensed, that's art / levels / sound that has to be cut and removed from the game. Imagine having to do all the PR for your game BY YOURSELF, arranging dozens of interviews and appearances and media campaigns and taking 200 screenshots and... etc. Give them more respect!

## Week 2
The function of the 10 is to refer to a line number. It starts at 10, instead of 1, because this allows more lines of code to be inserted before this line if a need should ever arise to add some functionality in our program before this line.

The 10 PRINT line prints back-slash (`\`) and forward-slash (`/`) randomly, in a loop, which proceeds to create the effect of a generated "maze". The way it works is that it prints 205.5 + a random number between 0 and 1, with seed 1, casted to the character data type. This truncates the sum, which is between 205.5 and 206.5, resulting in either character 205 or 206, the PETSCII respective character codes for back-slash and forward-slash. It then goes back to the beginning of the line and executes the same code again, creating an infinite loop.

Software studies focus on the form and nature of the code itself, the processes involved in creating it, and the cultural context of the code. Platform studies is more related to the actual hardware specifics of the application, such as how the computer accomplishes a given task with its physical components. This is highly relevant to game development, as both sides of this are incredibly deep topics, and it is difficult to be a master of both, yet knowing how to write software that fully utilizes and takes advantage of the specific nature of the platforms that you are developing for can be critical in making a given game as fun and performant as possible.

> Good reflection. Also keep in mind that this class won't meaningfully explore the platform-side of game development too much, if you were expecting that. Look more into the CS curriculum, take a Ramsey Nasser or Ivan Safrin class for more in "engineering" than "general development", if that's that you're interested in.

## Week 3

The limitations that the text brings up are issues in difference of hardware difference, and more particularly hardware differences that affect how the user interacts with the system. The two examples the text provides are that first, the Commodore 64 has characters on its keyboard that modern keyboards do not, meaning that creating a system for typing these characters is non-trivial. The other example is that the output on a CRT screen from the 1980s would have been significantly different in character than it would appear today on a modern LCD screen.

The variation in figure 15.5 is considered inferior to the canonical 10 PRINT by the text, as it lacks both its elegant simplicity of code, and its output is irregular and messy looking.

The random sound generator at the end of the chapter exists to illustrate that, as far as the Commodore 64 is concerned, audio and graphics are not two sides of the same coin. Representing audio on the C64 is much more difficult and complex than representing graphics, especially in the case of generating graphics. This is in part because while the C64 has a large catalogue of instantly-usable graphics in the form of PETSCII, it does not have such a thing for audio notes, so they must be constructed manually.

> Good reflection on the random sounds and how we work with sound vs. graphics. I wish you elaborated a bit more on the figure 15.5 analysis, however.

## Week 4

A good port is a one which remains as faithful as possible to the original production of the work while adapting to the conditions of the destination platform so as to replicate the _experience_ of the original game as closely as possible.

On the Apple II, there are no diagonal line characters available like there are in PETSCII; instead they were required to use the back-slash and forward-slash characters, which are non-adjacent. The resulting effect is less visually pleasing in both its result and in the code generating the result. The former is because the back-slash and forward-slash characters are not full-height like PETSCII's line characters are, which lessens the impression of the characters acting as maze walls. The latter is because the the back-slash and forward-slash characters are non-adjacent, and so more complicated transformations of the randomly-generated numbers must be performed in order to select the two characters.

Esoteric languages are languages that are not designed entirely for a practical purpose, and instead explore other purposes, such as aesthetics or minimalism. They are designed not to necessarily be useful, but to instead demonstrate interesting spaces and applications of formal languages to create interesting code, for the sake of exploring what code can be.

## Week 5

### Midterm Game Pitch

- _Conceptual_: A cyborg ninja is trapped in a torture chamber where he must dodge a progressively larger number of lasers until his captor is satisfied.
- _Mechanical_: A timer counts down, before which the player can see what directions the lasers attacks will be coming from, as they will be hitting a translucent barrier. The player can position themself three-dimensionally to avoid the lasers. When the timer counts to zero, time goes into slow motion, gravity decreases, and the laser penetrate the barrier from all directions to span the chamber. The player can jump up and control themselves in the air to dodge all of the swords. Each time they do so the round succeeds when all lasers span the chamber and the player has not been hit. The following round there will be an additional laser.

### Midterm Game Photo
![Concept Photo](http://i.imgur.com/WKnhF2c.jpg)

## Week 6

A unicursal maze has a single available path. It may wind around and form complex patterns, giving it the appearance of a maze, but the traversal of the maze requires no decisions — only one path can ever be traversed. It is impossible to fail a unicursal maze if the path is followed to completion. A multicursal maze has multiple possible paths, and while there may be more than one successful path, there are also paths that do not lead to any exit that are dead ends. 

Claude's Shannon's mouse *Theseus* was able to traverse the maze by recording its decisions. The first time it goes through the maze, it blunders around randomly traversing the maze until it finds the correct path. However, in the process the electronic relays record the decisions that the mouse maze to reach the correct solution. For example, any passage that the mouse traverses twice it then knows not to traverse at all on its second time through. Thus, on its second time through the mouse is able to perfectly traverse the maze.

I would argue a maze actually provides a lot of structure to an otherwise unstructured space. It compartmentalizes everything and defines discrete paths, and if there is a goal, it delineates at least one exact path that will lead directly to the goal.

## Week 7

Figure 30.4 depicts an early revolution in computer memory design called magnetic core memory, which aligned magnets in a grid and changed their magnetic fields as a way to store information. The authors included this as an example of the friendliness of the grid to humans. As the author says, "The grid is an essential geometry of computation." The regularity of the grid makes it intuitive to reason about, which is why we choose to structure many of our most complex creations using the grid.

The point Figure 30.5 is trying to make is that aligning the characters output by 10 PRINT into a grid is a key aspect of our ability to immediately interpret its results as something interesting and deep. When they are aligned into a single column, we lose almost all of our ability to perceive the gestalt the author talks about — what we're left with is just an infinite succession of diagonal lines.

Needlecraft and computer programming are similar in that the two of them both formalize distinct unitary processes that can be repeated to generate surprising results. In the same way that a herringbone pattern in weaving is a simple motion repeated countlessly to form a much larger complete picture, generation in computer programming is often a product of the same aggregation of the results of simple repeated instructions.

> ROBERT: good reflection on the reading and the importance of grids, good work on using the word "gestalt"

## Week 8

The chapter suggests that the main reason people gamble is because there is an incomparable thrill to deciding to leave a part of one's life up to chance, rolling the dice, and winning. There is both a sense of prescient control and wild abandonment that comes with letting destiny take the wheel. The control comes from seeming to have an ability to very quickly manipulating one's fortunes, while the recklessness, obviously, comes in hand with that illusory sense of control. Either way, it is doubtlessly thrilling.

A chance operation is a result that forms from a process performed on a set of known parameters that are combined in such a way that the resulting system is too complex to trace back to the original parameters. We often confuse this with randomness, as the system is such that any process or parameters are obscured. True randomness is spontaneous and has no parameters. No process can create true randomness, as by its very nature, if it is created by a process, then the result must be deterministic.

This is why it is so difficult to create randomness, as we cannot really "design" randomness, because by the very act of designing a random system, we have created something that is inherently non-random. If we create something that acts in a specific way, following a procedure that we develop, it instantly is no longer random. Whether true randomness actually exists in the universe is still up for debate, or if anything that appears random is simply a chance operation, the process and parameters of which we just do not yet understand.

## Week 10

It feels very Canadian because of its multicultural orientation. The author discusses how Canada has a strongly established belief in multiculturalism, which is reflected in the choice of characters and feel of the narrative.

The author makes the point that Jagged Alliance 2 is not necessarily truly realistic. It is instead true to the popular understanding of the mercenary lifestyle as it existed in 1990s culture. In this was the game was true to its audience's expectations, and although not an accurate experience in reality, it satisfied its audience as true-feeling portrayal. It allowed players to immerse themselves in the mercenary lifestyle that appealed them.

The culture and the economic realities of the games industry changed immensely from the 1990s to the 2000s. Games were expected to be immensely more detailed and provide increasingly more complex and deep environments, stories, and gameplay. Correspondingly, games became incredibly more expensive to make. To make up for these higher costs, games had to focus upon a much broader audience. As a result they, by and large, had to distance themselves from romanticized portrayals of independent military dominance in the form of the mercenary. Niche games and mid-level games also largely fell away because they could not cater to the larger required audiences.


## Week 12

*what did the JA2 coders use comments for? what did they say with them?*

When converting from Deadly Games, Chris Camfield used notes at the top of the file to indicate code structure and progress in the conversion process. The teams also used comments to temporarily ignore portions of code to observe their side effects. In a singular case a very large comment was used to document the entire design of a large portion of the AI system, expressing the intent, reality, and goals of the system. Most often, however, they were simply used as brief annotations to describe code which may have been obscure in function.

*summarize the "greatest attack value" algorithm thought process in 1-2 sentences... what is the main question it is trying to answer, and how does it break it into smaller questions?*

The question the algorithm is trying to answer is, "Who does the current soldier target for an attack?" It breaks the problem down into smaller ones by asking a number of questions about whether a given target is permissable or practical to attack. For example if game rules currently make them impossible to target (such as if they are dead), or if the chance of hitting them is very low or non-existent, the current soldier will ignore that potential target and move on. 

*what is a "data-driven" approach to game programming, and why is it used?*

Data driven programming is an approach that places an emphasis on decoupling game data from game logic, with the goal of allowing as much of that logic to be parameterized by the data as possible and enabling designers to rapidly tweak and perfect the feel and balancing of the game without having to consult engineers, themselves be able to program, or recompile the entire game.

*what is "crunch" and how did it affect JA2's development?*

Crunch is when teams work above a 40-hour work week on a game, and it is often unpaid. The JA2 team at SirTech was deep into a crunch throughout the summer of 1998, which culminated in them issuing an ultimatum to Ian Currie: Either their complaints be addressed or they would quit the project. Currie acquiesced to their demands and everyone was happier for it.