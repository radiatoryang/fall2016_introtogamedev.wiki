## read 10PRINT ch. 10 and ch. 25, PDF is free here: http://10print.org/

## play Rat Chaos http://debacle.us/ratchaos/ and try to see every possible ending

- what is the function of the "10" in the 10PRINT code, why is it there? why do we NOT use similar practices today?
- what does the "1" in "RND(1)" of the 10PRINT code do, why is it there?
- what is an "esoteric programming language", and why do they exist?
- in light of this reading and your text adventure homework, what do you think the code for Rat Chaos looks like? imagine, how was it organized?

***
add 100-ish word responses below here:
***

Kimberly:
The "10" in "10PRINT" refers to line number 10, "the most conventional starting line number in BASIC." Writing code while skipping increments of 10 allowed programmers to easily insert code between lines, and also eased the hassle of constantly tweaking line numbers in code. This is no longer common practice because line number no longer serves as a core functionality of code. (Many text editors even allow the option to hide line numbers.)
"RND(1)" returns a random number from 0-1, meaning that it will return either 0 or 1. This is used to either round 205.5 up or down to 205 or 206, randomly printing \'s and /'s.
"Esoteric programming languages" are unconventional approaches to programming that are more expressive and experimental rather than efficient. They exist for the same reasons poems or paintings exist--because people find value in expression.
I imagine the code for Rat Chaos to be full of "if" statements, simply due to the sheer amount of choices/paths the player has.

Quan:
The function of the "10" in the 10PRINT code was to make it easier for the programmer to jump to a specific line in the code for consistent looping. It is also considered the most "conventional starting line number in BASIC," as well as allow for easy manipulation and addition of new lines of code. We no longer use similar practices today because there are easier ways to construct a jump functionality. 

The "1" in the "RND(1)" of the 10PRINT code functions as the upper limit of the random function RND. Since RND computes a random number between 0 and the value passed into the function, RND(1) would generate a number between 0 and 1. The reason why this line of code is there is so that the value 205.5 can fluctuate between 205 and 206. The computed value inside the CHR$ function is rounded before use. If the number rounds towards 205, a "\" is printed, and if the number rounds towards 206, a "/" is printed, thus creating the maze.

An "esoteric programming language" is a programming language that focuses less on the clarity and efficiency. Rather than those 2 traits, these languages are created based on the values that the creators value more - for instance: aesthetics. They are also used to "test programming language design and comment on programming languages themselves."

I imagine that the code for Rat Chaos looks chaotic. Since there are quite a lot of different endings and choices a player can make during their gameplay I imagine that there is either a single large function that manages the entire game with a great number of conditionals, or a large number of functions that branch and connect each other.

Tiffany Lieu
The "10" in the 10PRINT code is the most conventional starting line number in BASIC. It is easy to add/multiply the line number if you want to add more lines to the code. We don't use this anymore because we have line numbers beside each code of line so it's easier for us to just go straight to the number of line code and edit the code. The "1" in "RND(1)" of the 10PRINT code means that the user will get a random value between 0 and 1. The esoteric programming language is a weird language that test or comment on programming languages. It exists because they want to test the proof of their own concept. Rat chaos's code is going to be very similar to the one that we are coding now (a bunch of conditional statements and a lot of nesting conditional statements). 

Harvey Choi

The 10 in the 10PRINT code is the most conventional starting line number in BASIC. Instead of numbering the lines in increments of 1, it is easier and much more useful to number lines in increments of 10 because the programmer can always add lines if he chooses to and more easily if a problem occurs in the program development. Now, we do not use line numbers, but we use them to simply look for the line number and edit the code if there is a problem with the code. Line numbers is used as a label in the modern days for program development.
RND stands for random, and the program gives the user a random number after it randomizes through the random-number generator. The 1 is saying that the random value that it will give the user is between 0 and 1. Usually, the 1 is there when the programmers want the users to get a number at random. But, any number can be put in the parentheses.
Esoteric Programming Language is a "weird language" that programmers use because they do not want to focus the values of clarity. This language is used to write their own code with their own aesthetic properties and a two-dimensional space.
Rat Chaos looks like it was coded with a lot of "if" statements because one choice leads to another choice, therefore makes a story. Using esoteric programming language, the programmer used a two dimensional space to code this and not focus on clarity, rather he focused on just the story and how to produce the story in a fun way to the users. Classes were also used, but it included a lot of "if" and "else if" statements that connects one choice to another, and eventually, letting the story come to a conclusion whether the user likes it or not, but it came to that through the users' choices.

Orlando:
Line "10" is "the most conventional starting line number" in BASIC. Numbering lines in increments of 10 comfortably let users insert more lines just in case something messes up in the code. However, today line numbers are no longer used because line numbers are unnecessary to actual development of the code. We no longer need to type them.
RND is used to randomly generate and return a number. RND(1) has a 1 as it returns a random number from a range of 0 to 1 (not including 1 itself). This is used to essentially fluctuate between two values such as 205 and 206.
Weird or "esoteric" programming languages are primarily used to test the boundaries "programming language design".
"Rat Chaos" most likely has a similar code structure to the text adventures we coded. That means that it probably uses a lot of conditional statements and functions to move onto certain branches of the story that the player can possibly play through.

Fannie: The function of the line "10" is to number lines of and in the case of the programming in BASIC, it is the most conventional starting line number to start at. By number in increments of 10s, it allows the users to insert more lines easily if a problem arrises. The lines therefore would not need to be renumbered. The reason why we don't use it today is because today's programming languages do not use line numbers as a language construct. 
RND is a function that takes a numeric argument (random number) and returns a number. In this case, since 1 is passed into the parameters, the number that can be returned ranges from 0-1.  RND(1) is there because it is invoked immediately after startup.
Esoteric languages or "weird languages" test and comment on the programming languages. They exist because it is designed to test boundaries in different programming language designs as a proof of concept. 
While playing Rat Chaos, I noticed how similar the structure was to the text game that we made during class. There would be a lot of conditional actions if this happens, then this will happen, or if this doesn't happen, you cannot do this. A lot of these actions are based on your own choices. I found that these choices were really intensive and a lot of planning. 

Kevin Zeng

> The 10 defines the line number of the code, “the most conventional starting line number in BASIC”, useful for appending code before and after, rewriting lines, and when there was “limited screen editing [while] programming”.
> We no longer use line numbers for code, because of object-oriented programming standards have more requirements so that programmers won’t use GOTO functions. Anchors are more useful than line numbers, because it’s dynamic in comparison to static line numbers.

> The “1” allows the function RND to randomly return a floating point value from 0 to 1 (excluding the value of 1). This decimal from 0 to 0.999 allows the previous floating point, 205.5, to range from 205.5 to 206.4999. This means half the time this value is truncated to an integer, either a character of ascii value 205 or 206. This causes the PRINT function to print forward and backward slashes: ‘\’ and ‘/’. The whole idea is it creates a neat random maze.

> Esoteric languages involve “the invention of entirely new languages with their own aesthetic properties.” It’s a form of art in the programming language, much like the form of letters in the alphabet of many languages. This art has to be readable to convey a meaning beyond words. “The point of such a program, and such a programming language, is to confuse and muse” as a source of entertainment for porters, who have to read the code.

> The code for Rat Chaos is probably organized into functions linking to more functions, given the screenshots of the Twine engine, as an engine is organized for procedural content creation. Anchors, the html tag <a>, behave like the GOTO function in BASIC. But, for all we know, the code could be a mess, but let’s look at the Javascript file on the website. It has a lot of functions about create HTML nodes. Very organized.

Laila

The 10 in the 10PRINT code is there as a conventional starting line number. It made it easy to add, remove, and reference lines. We don’t use this today because line numbering doesn’t have an effect on how we write our code. The function RND returns a random number between 0 and the number passed into the function. So RND(1) returns a number between 0 and 1.  This is used because we want the value passed into CHR$ to randomly fluctuate between 205 and 206. Esoteric programming is a “weird language” that focuses on the aesthetic aspect of writing code. It’s an unconventional way of approaching code writing and it aims to “test the limits of programming language design.” The code for Rat Chaos looks like it was written with a lot of conditional statements. While playing, I realized there are many possible endings. Sometimes different actions will lead to the same ending. Maybe the programmer also had multiple functions so that the program can branch into different functions based on certain conditions.

David
- Numbering lines in increments of 10 allows for additional lines to be inserted more easily if the need arises during the development.  So when there is a problem, it will be much easier to get to that line where the problem occurred and fix the problem.

- RND function creates a random number.  RND(1) will create a random number between 0 - 1.  And this random function allows other programs to be tested by a programmer.  

- Weird languages or "esoteric languages" test the limits of programming language design and comment on programming languages themselves.  The test the "boundaries of the program.

- Rat Chaos probably looks similar to what we did for the Text Adventure assignment.  It probably has many conditional statements and different outcomes according to them that will depend on the input of the player or the user.  But the difference is that the different outcomes depend on the "links" that players click on.  "/#a.4.5" will be added onto the link instead of having an if statement like if (currentRoom == "Bedroom") {}.

Saif:

The 10 in the 10PRINT code served as the conventional starting line number in BASIC. Most programs usually started with a line number 10 and increased in increments of 10. As a result, this allowed any additional lines to be inserted more easily during the program development. Specifically, they didn't need to renumber the lines and their references were not changed. We don't use this today because the way we number our lines have no impact on the editing of our code.

The 1 in RND(1) serves the upper bound for the RND function. Since the parameter is 1, the RND function returns a random number between 0 and 1. Consequently, this allows the 205.5 in the CHR parameter to change between 205.5 and 206.5. Since the value gets truncated in the CHR function, we either get a 205 or 206 as our parameter. This corresponds to '/' or '\' in ASCII values which generates a random maze.

An esoteric programming language is a new language created by programmers that disregard the values of clarity or efficiency for their own aesthetic properties. These types of programming languages are the emodiment of the person who created it and serve to resemble abstract and interesting ideas. One of the examples that I liked was the minimalistic approach to programming and trying to represent an entire language using only 7 characters. 

I feel like the code in Rat Chaos is probably really long. It seems like it has so many ending and choices for specific events. I am pretty sure they have many nested conditional statements inside some sort of large update function.

Calvin: 
The “10” in the 10PRINT code is there because it is the most conventional strating line in BASIC. It allows for an easier way to manipulate code and it also structured the code to make it easier to read. Nowadays, line numbers are unnecessary for coding as they are just visual references now. The “1” in RND(1) is the parameter for the upper bound of the random function. It would generate a random number between 0 and the passed in parameter. An esoteric programming language is a “weird” language that doesn’t focus on clarity but rather aesthetics. I believe that the code for Rat Chaos would look similar to our text adventure homework. There would be a lot of conditions that would have to be met in order to proceed to the next scenes. 

Dinesh

The “10” in 10PRINT represents the line number of the program. In BASIC, 10 was often used as the starting line number. Line numbers were also incremented in 10’s, since that made it easier to add/remove lines later if the programmer needed to. Today, line numbers aren’t used as a fundamental “construct” of programming languages. So, there’s no reason for us to number in increments of 10; rather, we can number the lines normally so code is much easier to understand.

The 1 in “RND(1)” is a parameter for the RND function that tells it to return a random number in the range of values from 0 to 1. Always passing 1 as a parameter allows the RND function to return the same random number in each instance.

Esoteric programming languages are “entirely new languages” with their own “aesthetic properties.” These programming languages are created less for productivity and efficiency, and more for their unique aesthetics.

I see the code for Rat Chaos looking a lot like the code for my text adventure game (although obviously a fair deal more complicated). The general layout and concepts remain the same between the games. The state that you’re in always changes based on option presented to you. So, the programmer just has to write code that represents each of these states, and compensates for movement between the states. 

Adrienne:

Lines of code were numbered in increments of 10 so that programmers could easily write more code without renumbering them. The "10" in 10PRINT code is there because 10 is "the most conventional starting line number in BASIC". We don't use it anymore because programming languages these days do not require them to be typed out. RND randomly returns a number between 0 and the number that is passed in the parameter. The "1" in RND(1) allows a random number between 0 and 1 (excluding 1) to be returned. Esoteric languages (or "weird" languages) focus on aesthetics and exist to "test
the limits of programming language design and comment on programming languages themselves". The code for Rat Chaos has many conditional statements since there are so many rooms and choices for the player to make.

Matthew:

The “10” in the 10PRINT code is the “most conventional starting line number in BASIC”. Incrementing the number lines by 10 leaves room for additional lines to be inserted if needed without having to fix the numbering of succeeding lines and the references to them. We do not use similar practices because today’s languages can simply allow a label to be attached to the target line instead of a line number.

The “1” in RND(1) returns a number between 0 and 1. This is used to round 205.5 down or up to 205 or 206, which are the two characters that make up the maze. 

Esoteric programming languages focus heavily on aesthetics rather than clarity and efficiency. They exist to “test the limits of programming language design”.

The code for Rat Chaos probably looks similar to the text adventure game. The outcomes are probably determined using nested conditional statements. 
