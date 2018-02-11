### Applying SOLID principles
* **SRP (_Single Responsibility Principle_)** 
> A class should have only one reason to change
>
> -- <cite>Uncle Bob Martin</cite>

**Inventory:** creating InventoryManager we decoupling the Inventory class from methods related to the interaction player-items.

**Output and input:** creating these two packages, we encapsulate the printing methods, decoupling almost every class in our project. 

**Character:** we decoupled the Character class factorizing his stats into the CharacterStats class.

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