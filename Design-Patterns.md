## Creational patterns
### Singleton
![](https://raw.githubusercontent.com/SantiGodoy/ProyectoDSS/master/diagram/InventoryManagerSingleton.png)
### Abstract Factory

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
### Template Method
![](https://raw.githubusercontent.com/SantiGodoy/ProyectoDSS/master/diagram/ConsoleOutputTemplateMethod.png)