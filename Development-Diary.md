# Week 1| 19th-26th October 2017
In this week, we will propose a generalized view of the game, the genre and the most basic classes of our game (character, types of characters, items, map, etc.).
### What is our game going to be about?
Our game will be an RPG and will be based on different existing games such as Final Fantasy Legend for Game Boy.
### Game rules Version 1.0
1. The player creates a new character, choosing his gender and giving it a name, finally, the player can start the game in an initial zone.
2. The playing field is a board with several zones.
3. The goal is to reach the end of the board (final zone).
4. Each zone has a set of exits (from 1 to 4), that lead to other zones (up, down, left, right) and these exits can be open or closed (we need a key).
5. A zone can not have all its exits closed, at least the entrance is open.
6. Each zone can have some items or chest in the open (we need a key).
7. In each zone can arise enemies randomly, when this occurs, a battle starts.
8.  There are save points.
9. The main character has a name, attributes (health, strength, agility, defense, etc), a level and experience points.
10. Each time the level increases, the player chooses which attribute he wants to level.
11. The main character has an inventory (set of items).
12. The main character can equip weapons and armor, with their statistics and requirements to be equipped.
13. Each weapon has its own special ability, which can be used by the main character consuming ability points (mana).
14. Consumables can reestablish health and/or ability points (mana).
### What are we going to do next week?
Well, we will try to change some features of the game, adding some new ones or removing others. Also, we want to apply, the SOLID principles (SRP, OCP, LSP, ISP, DIP) in order to improve our design.
# Week 2| 26th-2nd November 2017 
### Game rules Version 1.1
1. The map is composed by zones
2. Each zone is composed by 'minizones'
3. The player can travel to an adjacent zone or minizone
4. There is a posibility that an enemy spawn in a minizone and a combat against him is established
5. The goal of each zone is to reach its final minizone, where a special enemy (boss) is waiting
6. If we defeat the boss we can travel to an adjacent zone
7. The difficulty level of each zone increases with its distance to the initial one
8. The game ends when the player reaches the final zone and defeats the final boss
9. There are multiple ways to get into the final zone
10. Removed from the game the weapons and armor use requirements, so the character can equip any equipable item
11. The character can get abilities when he reaches certain levels
12. The level increases obtaining experience points from enemies defeated
13. Player stats can be also leveled with these experience points
 
# Week 3| 16th-23rd November 2017
# Week 4| 23rd-30th November 2017
# Week 5| 30th-7th December 2017
# Week 6| 7th-14th December 2017
### Output and Input classes
In order to reduce the coupling and increase the cohesion of most classes, we're going to create input and output classes that will contain all the printing and input methods.

We want to give more flexibility to the usage of these classes, so we're going to use the strategy pattern because in that way, if we want to add another input or output, we have just to create another class and pass an instance of this class to the context class constructor. This is necessary in case we want in the future to have a graphical interface for example or another way to read the data.

There will be two printing options, one with the standard terminal coloring, and another with a colored terminal. This needs to have an abstract class that implements the outputs methods that will always be in the standard coloring and then two subclasses that implement the methods that will vary from one output to another, so we will apply the template method pattern here.
# Week 7| 14th-21st December 2017
### Generating the classes
We have used a java extension for StarUML to generate all the .java files of our project from the UML diagram in a simple and quick way, since it also generates the prototypes of all the methods that we have defined in the diagram.
### Structuring the project
We can use external libraries in the future and we want to compile and execute our project in a simple way, so we are going to use the Maven Framework.

Maven generates a package structure with a pom.xml file that allows us to add dependencies to external libraries or plugins easily.

### Injecting dependencies
We're going to use the Spring Framework to inject the dependencencies and satisfy the DIP. In this case we're not going to use Spring annotations, we will use the BeanFactory class. 
# Week 8| 28th-4th January 2018
# Week 9| 4th-11st January 2018
# Week 10| 11st-18th January 2018
We have finished the XML file with all the dependencies that we're going to use in the game and we have fixed all the errors produced by Spring and Maven compilation.

To load the Spring XML file using a bean factory, we have created a finished the Loader class. Although, we can't save the current game in a XML file because we are using a deprecated way to inject the dependencies.

Using DOM Parser, it generates a new XML file with the updated data, but DOM Parser adds the autowire tags from the new spring annotationsm so we can't load the game again from this new file. We don't now how to fix this problem, there is no way to create a custom XML format in a simple way with DOM Parser.  
# Week 11| 18th-25th January 2018
Created DecisionEngine in order to start the game and manage the game control flow.
Removed the World, Minizone and Zone objects from the Map classes to remove dependencies, we will use now only the id values.
# Week 12| 1st-8th February 2018
## Command Pattern
We have presented the project to our teachers and they gave us an advice, we can improve our code decoupling the Output classes using the command pattern.
We can create a lot of commands and associate them a string with the message in a hash table.
This allows us to manage the commands easily, but i don't think we have time to implement it with the exams.

We'll see...