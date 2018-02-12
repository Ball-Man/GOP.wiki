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
