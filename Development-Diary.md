* [Week 1](https://github.com/SantiGodoy/ProyectoDSS/wiki/Development-Diary#Week1|19th-26thOctober2017)
* [Week 2](https://github.com/SantiGodoy/ProyectoDSS/wiki/Development-Diary#Week2|26th-2ndNovember2017)
* [Week 3](https://github.com/SantiGodoy/ProyectoDSS/wiki/Development-Diary#Week3|2nd-9thNovember2017)
* [Week 4](https://github.com/SantiGodoy/ProyectoDSS/wiki/Development-Diary#Week4|9th-16thNovember2017)
* [Week 5](https://github.com/SantiGodoy/ProyectoDSS/wiki/Development-Diary#Week5|16th-23rdNovember2017)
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
### Applying SOLID principles
* **SRP (_Single Responsibility Principle_)** 
> A class should have onlye one reason to change
>
> -- <cite>Uncle Bob Martin</cite>
* **OCP (_Open/Closed Principle_)**
> Software entities should be open for extension, but closed for modification.
>
> -- <cite>Bertrand Meyer</cite>
* **LSP (_Liskov Substitution Principle_)**
> Objects in a program should be replaceable with instances of their subtypes without altering the correctness of that program.
>
> -- <cite>Barbara Liskov</cite> 
* **ISP (_Interface Segregation Principle_)**
> Many client-specific interfaces are better than one general-purpose interface..
>
> -- <cite>Robert C. Martin</cite> 
* **DIP (_Dependency Inversion Principle_)**
> Depend on abstractions.
>
> -- <cite>Robert C. Martin</cite>  
# Week 3| 2nd-9th November 2017
# Week 4| 9th-16th November 2017
# Week 5| 16th-23rd November 2017 
