#Week 1  

  Localization, Release Engineer, Community Manager and Customer Support caught me a little bit off guard. I was surprised by these rules because I never imagined doing them and they are incredibly unsexy. On a large triple A game, these roles are undoubtley valuable. Localization for example, would make it much easier to make more money off a title, the primary goal of triple A games. The roles that sounded the best to me were Designer and Systems Designer. Localization and legal probably seem the worst.  

  Game Development is the task of creating a game, doing this involves answering all of the parts of the Door Question presented by Liz England. It is an incredible amount of work which requires a huge variety of skills. Creating a game requires collaboration due to the variety of skills needed and the amount of work which the task calls for. It is not sexy, magic work, but hard, mundane work. It involves painstaking attention to detail because the smallest oversight can result in the failure of the game. Game development is different than game design, because game development is actually doing it and design is coming up with the idea. A designer could create a whole game in a design doc, but without the right team and a huge amount of work even the best designed game could never be developed. 

> ROBERT: You imply that localization is a triple-A thing... is there no room or reason for localization in indie games? Or what if you designed a game without any words? etc. Broaden your idea of localization beyond just translation -- like, at GDC, localization gets a whole track of talks, it's really surprisingly big and important. Or imagine all the Japanese titles that get translated to English / Western audiences... it's not just words, it's lots of sensibilities and culture, right? Localization isn't just English to X, it's also X to English.

***
#Week 2
The function of the “10” in the 10PRINT code is organization. The “10” is the line number. When the 10PRINT code was written, the coder had to write the line number’s by hand. This is very different from today where the text editor determines the line number. The “10” i the first line, but it is labeled as the 10th incase mistakes were made. Creating lines in the order: 10, 15, 20 allowed for mistakes. GOTO functions were also very common so if a mistake was made that forced the coder to change the line, it would break all of the GOTO functions. By number this way additional lines can be added in between without breaking the code. This practice is not used because of text editors numbering code themselves and GOTO statements falling out of favor.

10PRINT randomly generates a maze like pattern. It uses 205.5 to determine whether “/” or “\” is printed. To accomplish this, the program randomly selects 1 or 0 and adds the value to 205.5. This float is then truncated to either 205 or 206 which corresponds to the ACII code for either “/” or “\”.


Software studies focus on writing code. It focuses on what the code can do. Platform studies is closer to the metal. It focuses on the physical limitations of the hardware. Both are relevant in game design. In class we are focusing more on software studies, but we have talked about topics which require a knowledge of hardware studies (gpus, etc.)

> You've written Journal #2, and it's been marked as excellent.
***

#Week 3
This chapter of 10 PRINT argues that the Commodore 64 emulator has limitations rooted in its hardware, when compared to the original machine. Interestingly enough todays hardware is much better at accomplishing tasks, but the emulator has to work with different peripherals which make it harder to interface with it. Both the keyboard and the screen are mentioned as hardware limitations in this chapter. Keyboards are configured differently today and monitors display differently. 

The code of 15.5 is not as elegant as 10PRINT. 10PRINT also makes a cleaner pattern in its original form on the C64, but to play the devils advocate, I do think that if the different look of 15.5 is the coder’s intent than the code might be more elegant than it appears to be when being viewed in the lens of 10PRINT. The text views 15.5 as a knockoff 10PRINT, but it could also be viewed as a mod, or something inspired by 10PRINT with its own visual goals.

Basically sound is a lot harder than random visuals on C64. The problem is that the code generates “randomness” in the same way, but there is no prefabed character to grab for sound, there was no sound equivalent for ASCII. This means that something needs to be arranged, created on the sound chip so the program can go grab it like it grabs an ASCII character.


> You've written Journal #3, and it's been marked as excellent.

***
#Week 4

A good port should feel the same way as the game is intended to feel. It is like translating a russian novel well. It involves more than just simply just reading it and translating it into the right language, the words need to have the same connotation, the same feeling. In games this means you need to think about how the person will be interfacing with the game on this new port, this might involve new key mapping. This involves translating the graphics correctly. It might also involve making changes from the original which make the port feel like the original. 


A good 10 PRINT port needs to be very conscious of the “/” and “\” it is using. Several ports cannot access the same slashes which the C64 used and a maze like pattern cannot be generated. The Perl Port used special slashes which solved this spacing problem and resulted in a maze like pattern being constructed, but it still had a very different aesthetic which made the program have a totally different feeling to it. 

Esoteric programming languages exist because people are inherently lonely, empty creatures. In esoteric programming languages, things aren't necessarily designed to be easily accessible, but instead are designed to create a feeling or reach an aesthetic point. Esoteric programming languages probably are not the easiest way to code, but they create code which can create a point without even being executed. 

***

#Week5
![Here is the sketch](https://files.nyu.edu/rwc250/public/midterm_sketch/shankProto.JPG)

A game of hygiene and violence. You and your toothbrush must teach them all, and escape this prison.

In this game the player moves using WASD. The player can attack by left clicking when facing an opponent in melee range. First the player must go down the main hallway and kill 14 prison guards. This will cause them to gain a key. This key will open the door into the main room. In the main room there are 86 enemies. The player wins the game by killing all of the enemies, 100 in total. 

***

#Week6

(1) what is the difference between a unicursal and multicursal maze? 
 A unicursal maze has one path. There are no choices for the maze goer, but to follow this path. A multicursal maze has multiple cursurals. The maze goes has choice. They can turn down multiple paths. These paths can be dead ends.

(2) explain how Claude Shannon's mechanical mouse knew how to navigate a maze, 
The mechanical mouse essentially knows how to navigate the maze through trial and error. Magnets are used to mark the wrong turns. The first go through the mouse makes every mistake possible and in a weird way makes a map. On the second run through the mouse makes no mistakes because the dead ends are already marked.

(3) can a maze-like structure signify anything other than confusion? how so?
Yes, All games are pretty much mazes in which stuff happens. A level can have one path or multiple paths, they do not necessarily need to be hidden or pretend to be something they or not, but within them the ludic elements of the game can occur. The complexity of the maze itself can add to these elements, to the mood or to a narrative.

> ROBERT: good reflection on the reading and maze aesthetics

> ROBERT: there is no week 9 journal here, so it has been marked as missing
***

##Week 9

30.4 depicts magnetic core memory. It stores information based on whether its switches are flipped clockwise or counterclockwise. This is similar to 10Print in several ways. One of which is it has two possible states. Clockwise or counter clockwise/ ‘\’or’/’. It also has some very obvious visual similarities. 
They are making the point that 10Print is only readable if it is on a grid. This might have something to do with their previous ideas about the magnetic core memory. If 10Print was just a column or ‘/’ and ‘\’, it would have no meaning. The structure makes it what it is not the information itself. 
Both create something that is greater than its parts. Small patterns can be replicated and structured together to make something which seems almost unrelated to the finished product. 
***
##Week 10

Uncertainty is the main reason people gamble. There is a chance for things to go very well or very poorly. The positive outcomes are exciting and appealing so people gamble for them. Getting a bad outcome can reinforce that a good one may occur soon. 
A chance operation is designed to play with randomness and to create something based off of randomness. Chance operations turn randomness into order. 
True randomness is difficult to achieve because the random numbers are being generated by a system, by a function. Generating randomness out of something which is specifically ordered is not true randomness. Also there are fewer variables involved in the fabrication of this randomness, the variable exists in a vacuum. 