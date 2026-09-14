<img src="oop-logo.png" alt="OOP module logo" width="120">

# Individual Coursework Assignment

## A Progressive Java Programming Journey

Welcome to your semester-long programming quest! In this series of assignments, you will build a **Dungeons & Dragons-inspired Java application** that will grow in complexity each week. This could also be described as a Role-Playing Game, or RPG. Through this fantasy-themed framework, you'll explore the core principles of **object-oriented programming (OOP)** including classes, inheritance, encapsulation, composition, and polymorphism.

Each assignment builds on the last, so it's essential to keep up with the weekly tasks. By the end of the module, you'll have created an object-oriented game simulation featuring characters, combat, inventory, and more.

|                                        |                                                                                       |
| -------------------------------------- | ------------------------------------------------------------------------------------- |
| **Weighting**                          | 50%                                                                                   |
| **Individual Feedback**                | Informal weekly feedback at Tutorials and in Labs from lecturer and lab demonstrators |
| **Working Mode (Group or Individual)** | Individual                                                                            |
| **Feedback Return**                    | Within three University working weeks in line with university guidance                |

> [!WARNING]
> The use of Generative AI for this assignment is strictly forbidden. It is very important that you understand these concepts before you can make use of these tools. Suspected cases of Generative AI usage will be taken seriously. This applies to **all** weeks of the assignment.

## Learning Goals

By completing this project, you will:

- Design and implement Java classes using OOP principles
- Use UML diagrams to plan and communicate your designs
- Apply inheritance, composition, and polymorphism in practical scenarios
- Develop readable, maintainable, and testable code
- Build a modular system that evolves over time

## Grade Weighting

This assignment is worth 50% of the overall module mark. There will be 4 separate components which will be released weekly over the first four weeks of the course **after** the Monday tutorial has taken place. Each week will be graded out of 12.5 marks, and forms 12.5% of the overall module mark individually. As a reminder, this assessment is only formally submitted **once**.

## Structure and Schedule

During each tutorial the requirements of the week's component will be explained, and this will be an opportunity to ask questions and work on the design together. Coding exercises will be tackled individually though discussing issues and problem solving together is **encouraged.**

There will be opportunities at each week's labs to get informal feedback on your progress for each step from the module lead or the lab demonstrators. You are highly encouraged to take advantage of this opportunity!

| Week | Theme                                                   | Focus/Concepts                                       | Weighting |
| ---- | ------------------------------------------------------- | ---------------------------------------------------- | --------- |
| 1    | [Randomness & Methods](#assignment-1--java-dice-roller) | Java Basics, Random number generation, method design | 12.5%     |
| 2    | [Character Creation](#assignment-2--character-class)    | Classes, fields, constructors                        | 12.5%     |
| 3    | [Inventory System](#assignment-3--inventory-system)     | Composition and collections                          | 12.5%     |
| 4    | [Job System](#assignment-4--job-system)                 | Inheritance, method overriding, polymorphism         | 12.5%     |

---

## Assignment 1 – Java Dice Roller

**This assignment is to be tackled individually. GenAI usage is not permitted.**

The aim of this exercise is to develop your skills in Java programming and to start to use Object Oriented principles when designing code and solving problems. This part of the assignment is worth 12.5% of the overall course grade.

Each week a new assignment will be released, which will be introduced during the tutorial and completed during the lab. There will be weekly opportunities for informal feedback before the official submission.

> [!IMPORTANT]
> It will be very important to keep up with these assignments as each week we will gradually build up on what was previously done!

### Learning Goals

By completing this assignment, you will:

- Design a basic application using UML
- Practice writing and running Java programs.
- Understand how to use **classes** and **objects**.
- Apply **methods**, **constructors**, and **random number generation**.

### The Task

Your task is to create a Java program that can roll different types of dice, display the results, and work as the foundation for future assignments. Different die sizes will be referred to using the standard notation of d followed by the number of sides on the die (e.g., 6-sided die is referred to as a d6, a 10-sided die is referred to as a d10).

### Task Description

You must create a **Die class** and **run the program** to test it.

1. Draw a class diagram to model the Die class as detailed below – Takes place during the tutorial. (2 Marks)
2. The Die class should include:
   - An instance variable for the number of sides (e.g., 6 for a d6, 20 for a d20). (1 Mark)
   - A default constructor to create a d20. (1 Mark)
   - A constructor to create a die with a given number of sides. (1 Mark)
   - A method `roll()` that returns a random integer between 1 and the number of sides. (2 Marks)
3. In BlueJ do the following:
   - Create at least two different dice (e.g., a d6 and a d20). (2 Marks)
   - Roll each die at least once and print the results. (1 Mark)

The remaining 2.5 marks will be awarded according to Code Quality and Presentation. Code should be readable, well structured, and follow appropriate Java conventions.

- Proper formatting and naming (1 Mark)
- Meaningful comments (1 Mark)
- Logical and clear structure (0.5 Mark)

---

## Assignment 2 – Character Class

**This assignment is to be tackled individually. GenAI usage is not permitted.**

The aim of this exercise is to develop your skills in Java programming and to build on the progress that was made in assignment 1. This part of the assignment is worth 12.5% of the overall course grade.

> [!IMPORTANT]
> It will be very important to keep up with these assignments as each week we will gradually build up on what was previously done!

### Learning Goals

By completing this assignment, you will:

- Understand **object composition** (using one class inside another).
- Practice **encapsulation** and **access modifiers**.
- Gain experience writing **constructors, getters/setters,** and **methods** that use other objects.
- Begin to model a game world with interacting classes.

### The Task

Your task is to expand the Dice Roller application from the last assignment to include a Character class that will hold information such as health, abilities, level and job for an individual or creature that exists in our world.

### Task Description

You must create a **Character class** and **run the program** to test it.

1. Draw a class diagram to model the Character class as detailed below. (1 Mark)
2. The Character class should include:
   - Fields to represent aspects of the character (1 Mark)
     - `private String name`
     - `private int health`
     - `private int strength`
     - `private int dexterity`
     - `private int intelligence`
     - `private int wisdom`
     - `private Die attackDie`
   - A Constructor accepting name, health, strength, dexterity, intelligence, wisdom, and an int with the number of sides the attack die should have. (2 Marks)
   - Implement the following methods (3 Marks)
     - `public String getName()` – returns the name of the character
     - `public void setName(String name)` – sets a new name for the character
     - All other getters and setters (health, strength, dexterity, etc)
     - `public int attack()` – Performs an attack by rolling the attack die
     - `public void takeDamage(int amount)` – Reduces health of the character by the specified amount
     - `public void printStats()` – Displays all information about a character
3. In BlueJ do the following: (3 Marks)
   - Create at least two different dice that are **not** d20s (e.g., a d6 and a d12). You will need one die for each Character that you create.
   - Create at least two Characters – A hero and an enemy
   - Mock a battle between the two. Call the `attack()` method on one and the `takeDamage(int amount)` on the other with the result of the `attack()` method. First character to go to 0 health loses.

The remaining 2.5 marks will be awarded according to Code Quality and Presentation. Code should be readable, well structured, and follow appropriate Java conventions.

- Proper formatting and naming (1 Mark)
- Meaningful comments (1 Mark)
- Logical and clear structure (0.5 Mark)

---

## Assignment 3 – Inventory System

**This assignment is to be tackled individually. GenAI usage is not permitted.**

The aim of this exercise is to develop your skills in Java programming and to build on the progress that was made in the previous assignments. This part of the assignment is worth 12.5% of the overall course grade.

> [!IMPORTANT]
> It will be very important to keep up with these assignments as each week we will gradually build up on what was previously done!

### Learning Goals

By completing this assignment, you will:

- Understand and use **ArrayLists** (or another collection class!).
- Practice **composition** – having one object manage a group of other objects.
- Design and implement **methods** to add, remove, and display data.

### The Task

Your task is to expand the application from the last assignment to include an Inventory **system** that will hold other objects which will be accessible from the Character class.

### Task Description

You must create an **Inventory system** and **run the program to test it.**

1. Draw a class diagram to model the **Inventory system** classes as detailed below. (1 Mark)
2. The **Item** class should include:
   - Fields to represent aspects of the item (0.5 Mark)
     - `private String name`
     - `private int value` (cost, power, rarity, up to you)
     - `private double weight`
   - A Constructor that sets **all** fields. (0.5 Mark)
   - Getters and Setters. (0.5 Mark)
   - `public void printStats()` – Displays all information about an item (0.5 Mark)
3. The **Inventory** class will manage a collection of **Item** objects.
   - A single field `private ArrayList<Item> items`. (0.5 Mark)
   - The following methods: (2.5 Marks)
     - `public void addItem(Item item)` – adds an item to the ArrayList.
     - `public boolean removeItem(String itemName)` – Remove an item from the ArrayList and return true if an item was removed.
     - `public void showInventory()` – Print all items within the ArrayList.
     - `public double getTotalWeight()` – Returns the total weight of all Item objects within the ArrayList.
     - `public int getTotalValue()` – Returns the total value of all Item objects within the ArrayList.
4. Update your Character class to include a new field: (2 Marks)
   1. `private Inventory inventory`
   2. Adapt the constructors to initialise the new Inventory field
   3. The following methods to access the Inventory field through the Character class:
      1. `public void pickup(Item item)`
      2. `public void drop(String itemName)`
      3. `public void showInventory()`
5. In BlueJ you will do the following (2 Marks)
   1. Create a Character object
   2. Create several Item objects
   3. Use the pickup method from the Character object to "pick up" the Item objects that you created.
   4. Display the character's inventory.
   5. Test prior assignments features.

The remaining 2.5 marks will be awarded according to Code Quality and Presentation. Code should be readable, well structured, and follow appropriate Java conventions.

- Proper formatting and naming (1 Mark)
- Meaningful comments (1 Mark)
- Logical and clear structure (0.5 Mark)

---

## Assignment 4 – Job System

**This assignment is to be tackled individually. GenAI usage is not permitted.**

The aim of this exercise is to develop your skills in Java programming and to build on the progress that was made in the previous assignments. This assignment is worth 12.5% of the overall course grade.

> [!IMPORTANT]
> It will be very important to keep up with these assignments as each week we will gradually build up on what was previously done!

### The Task

Your task is to expand the RPG application from the last assignment to include a **job system** that will provide unique abilities to specific Character objects. A job will be the role that a character takes in the world, such as blacksmith, fighter, etc. Some examples will be provided!

### Learning Goals

By completing this assignment, you will:

- Understand and apply **inheritance** and **polymorphism** in Java.
- Learn how to use the `extends` keyword and `super()` constructor calls.
- Override methods to provide unique behaviours for different subclasses
- Strengthen your ability to design flexible, extensible OOP architectures.

### Task Description

You must create a **Job System** and **run the program to test it.**

1. Draw a class diagram to model the **Job system** classes as detailed below. (1 Mark)
2. Create at least two subclasses that **extend** the Character class. Some examples are listed below, but you can make your own: (6 Marks)
   1. Warrior
      1. Higher health and strength
      2. Overrides `attack()` to deal extra damage based on their strength (Roll dice + Strength)
      3. In the `attack()` method, add in a message that says "You hit the target with your sword and deal x + strength damage!" – Replace x with the amount of damage from the attack die.
   2. Mage
      1. Lower health, high intelligence
      2. Overrides `attack()` to deal extra damage based on their intelligence (Roll dice + Intelligence)
      3. In the `attack()` method, add in a message that says "You cast the Fireball spell and deal x + intelligence damage!" – Replace x with the amount of damage from the attack die.
   3. Healer
      1. Moderate health, high wisdom
      2. Has a unique method `heal(Character character, int amount)` that increases the health variable of a Character.
3. In BlueJ you will do the following (3 Marks)
   1. Create one enemy Character object and two adventurer Character objects with two different subclasses (e.g., Warrior and Healer)
   2. Use the `attack()` method on each different Character object. Take some time to notice the behaviour exhibited by the different subclasses. Are they all the same or are they different? (This question is not assessed, but important for your understanding).
   3. Test prior functionality.

The remaining 2.5 marks will be awarded according to Code Quality and Presentation. Code should be readable, well structured, and follow appropriate Java conventions.

- Proper formatting and naming (1 Mark)
- Meaningful comments (1 Mark)
- Logical and clear structure (0.5 Mark)
