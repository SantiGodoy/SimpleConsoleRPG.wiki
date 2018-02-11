## Creational patterns
### Singleton
![](https://raw.githubusercontent.com/SantiGodoy/ProyectoDSS/master/diagram/InventoryManagerSingleton.png)
### Abstract Factory
![](http://www.posterotech.com/images/icon8.jpg)

Because we have used Spring to inject all the dependencies, we have made use of an abstract factory since the classes don't worry about create instances. We create the instances in a xml file and then we inject them using the BeanFactory class. 
## Structural patterns
### Decorator
![](https://raw.githubusercontent.com/SantiGodoy/ProyectoDSS/master/diagram/ArmorRuneCombatItemDecorator.png)
![](https://raw.githubusercontent.com/SantiGodoy/ProyectoDSS/master/diagram/WeaponRuneCombatItemDecorator.png)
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