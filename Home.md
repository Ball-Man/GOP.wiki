# GOP
## What is it?
Gioco dell'Oca pazza,
A project required by our programming at Bologna's Alma Mater. Even if the only person who is going to read this is probably my professor, I'm writing this in English. Because it's cool.
## Overview
The project is (probably) going to have NO graphic interface. I say probably since I'm writing this a long time before the project even starts, so I might change my mind.
Also, I don't like colours. This means that the terminal version of the game would be black and white: But don't panic, aesthetics aren't the only thing in a game.
Main features:
* 2 - 4 players
* 40+ random tiles gameboard
* 40+ cards deck
* Gold coins
* A lot of fun
### About programming language
Cpp is the language I have to use for this project; It's a requirement and I can do nothing about it. Anyway, Cpp is a very unstandardized language when talking about it's style. It's used worldwide and on any platform, this means that a lot of different communities defined their own standard style. I personally chose the [Google cpp style guide](https://google.github.io/styleguide/cppguide.html), which I know, is uncummon. I don't know if you've ever heard of Google; It's an almost unknown company but it's growing in the last years and I've faith in them, so I chose their style guide.
One minute of honesty here: Following these strict rules for a small project like this was a little uncomfortable; Let's say that I 'almost' followed the guide in it's main parts.
### About documentation
I really wanted to use LaTex for my documentation, but I also wanted to use Github. And guess what? Github does not support LaTex. What a mess. I'll settle for this easy Markdown language.
## Classes
Of course I decided to use OOP, which means classes. Let's discuss the different 'branches' of the project:
### Utility
I wrote some utility classes, which are essencially ugly clones of some of the classes you can find in the std namespace. I made this choice since using std classes wasn't allowed by project rules(at least, I guess, since they over-simplify the work), but I believe there's no problem if I implemented them from zero.
In my case, I (re)implemented the string class(renamed String) and the template vector class(renamed Vector) which are essentially two of the most common and comfortable classes out there(seriously, I can't handle using cstrings anymore; We're in 2k18).
#### String
I've implemented the string class as easily as possible. It manages an heap-allocated vector of chars, and uses cstring functions to make operations between strings. The vector is deallocated thanks to the destructor.
I've also implemented the main operators for strings: +, +=, =, <<, >>(to work with std streams).
To be honest the input stream operator(>>) is pretty uncomfortable, that's why I also implemented the getline function which of course relates to the std getline function and which is much more reliable.
#### Vector
The vector class isn't much more complex than the string one. The principle at its base is the same, an heap-allocated vector(a generic type this time, thanks to templates), which is destroyed thanks to the destructor. The peculiarity of the vector class is its capacity. The string class is oversimplified, and manages capacity just when it needs to contain bigger strings, but the vector class is always initialized to a capacity which is the smallest power of 2 which can contain the given amount of data. This means that if e.g. our vector's capacity is 4 and we exceed it with a 5 elements request the capacity will be updated to the next power of 2, which is 8, creating enough room for any more additions.
### Game management
The game management is earned by different classes combined together thanks to the power of magic. Anyway, I won't be explaining every single class since some of them are just 'utility' classes, similarly to the previous discusses utility branch of the project(e.g. we have two non-classes, which are just functions in namespaces: rnd and screen, which helps managing pseudo-random numbers and screen output).
The main 'management' classes are:
#### Controller
Manages the whole game. Prints info, gets input from the user(s) etc.
#### Gameboard
Virtually represents the physical gameboard. Contains and manages the info about players, cards and more.
#### Player
The specific player class, which holds info about, guess who, players.
#### Deck
The deck class is one of my favourite. It's actually some kind of data structure(based on vectors) which manages the deck of cards(e.g. shuffle, draw).
#### Square and Card
But let's now talk about the main characters of this relation. Square and Card are two VERY similar classes which represent cards and squares in the game. They are abstract classes(pure virtual) used as models by specific cards and specific squares, and they define a method called Do, which gives the card/square the entire control, which makes for them possible to do any sort of thing(step forward, step back, earn coins, lose coins 

The relations between the main classes can be synthetized thanks to this simple UML:
![](http://ballman.altervista.org/gopuml.png)
### The game setup
Okay, okay, this is fine, but how does the game generates the gameboard and the card deck?
Easy, the gameboard is subdivided into cells, called squares. Each one of them can be empty, or have some special effect. At first, the game generates a random number of empty squares(min and max number of squares are in-code constants). After that, the game reads from a file called 'squares.mx', which contains all the special squares I wanted to define, and then shuffles all the special squares with the previously generated empty squares. The result is a random gameboard, which always contains the same amount of special squares, but which varies is length and density.
About the cards, the deck ISN'T random. A realistic deck isn't random-generated, but just shuffled. That's why I decided to define all the cards in a second file, called 'cards.mx'. The game reads all the cards and shuffles them. The result is a deck of cards, which is always the same, but every time with a different order. The deck management wants to mime a real deck; In fact, every drawn card is immediately discarded, and when no cards are left, the deck is shuffled again.

