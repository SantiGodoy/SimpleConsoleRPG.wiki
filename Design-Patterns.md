## Creational patterns
### Singleton
![](https://raw.githubusercontent.com/SantiGodoy/ProyectoDSS/master/diagram/InventoryManagerSingleton.png)

We just needed an instance of the inventory manager, but, mostly, to access to it from inventory event. With singleton pattern, we have a global access to the manager, not having to pass a reference of it as parameter to every event (see EventParameter).
### Abstract Factory
![](http://www.posterotech.com/images/icon8.jpg)

Because we have used Spring to inject all the dependencies, we have made use of an abstract factory since the classes don't worry about create instances. We create the instances in a xml file and then we inject them using the BeanFactory class. 
## Structural patterns
### Decorator
![](https://raw.githubusercontent.com/SantiGodoy/ProyectoDSS/master/diagram/ArmorRuneCombatItemDecorator.png)
![](https://raw.githubusercontent.com/SantiGodoy/ProyectoDSS/master/diagram/WeaponRuneCombatItemDecorator.png)

In order to have runes with different functionalities, but always a default functionality, we used a decorator pattern. In this way, we avoid having to create lots of subclasses that combine all of these functionalities.
### Adapter
![](https://raw.githubusercontent.com/SantiGodoy/ProyectoDSS/master/diagram/EventParameterAdapter.png)

We added a wrapper class called EventParameter because we couldn't use uniformly an event object since the event classes had a different number of parameters. So we wrapped the useful objects in a class in order to use it as parameter with each of the event classes being able to call the run method uniformly.
We adapted some inputs methods in the EventParameter class to obey the law of Demeter.
## Behavioral patterns
### Strategy
![](https://raw.githubusercontent.com/SantiGodoy/ProyectoDSS/master/diagram/InputStrategy.png)
![](https://raw.githubusercontent.com/SantiGodoy/ProyectoDSS/master/diagram/OutputStrategy.png)

Using this pattern allows us to have more than one output or input being able to change them in an flexible and easy way.
We have used the InputManager and OutputManager as Context classes, the InputHandler and OutputHandler as Strategy classes and the ConsoleInput and ConsoleOutput as concrete strategies.
If we want to use other input or output we just have to create another concrete strategy and pass it to the context class constructor.
### Template Method
![](https://raw.githubusercontent.com/SantiGodoy/ProyectoDSS/master/diagram/ConsoleOutputTemplateMethod.png)

We wanted to have two different ways to print text through the terminal: colored and the standard terminal output.
In order to add this functionality, we created two classes, but these two classes have methods with the same code (same colors), so we factorized these methods into a class called ConsoleOutput and we let the methods with different algorithms in the two specialized classes (ColoredConsoleOutput and StandardConsoleOutput).