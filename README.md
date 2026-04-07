## Prototype Design Pattern

## 📖 Overview
This repository serves as a practical exercise to demonstrate the **Prototype Design Pattern** through a simple animal classification system. The pattern is implemented using an `AnimalRegistry` to manage and clone standard prototype instances of various farm animals, showcasing an efficient alternative to traditional object instantiation.

---

## ⚠️ Problem Statement
In object-oriented programming, instantiating complex objects from scratch using the `new` keyword can become computationally expensive and repetitious, especially when a system frequently generates objects with similar base configurations. 

In this practice scenario, we are modeling a system that needs to rapidly generate objects representing different animals (Sheep, Cows, Horses). Each animal object requires initialization to set up default states, such as:
* Base physical attributes (e.g., number of legs)
* Standard diets
* Distinct sounds

Instead of running through the standard initialization logic every time we need a basic sheep or cow, we want to streamline the process. We also need the ability to take a standard object and slightly modify its properties (like assigning a specific `name` to a sheep or a `color` to a horse) after creation.

**The Objective:** We need to implement a flexible, efficient system that creates new animal instances by copying pre-configured templates (prototypes). This allows us to bypass the overhead of building objects from the ground up every single time, demonstrating how cloning can improve performance and simplify object creation.

## UML Class Diagram

<img width="654" height="327" alt="image" src="https://github.com/user-attachments/assets/24bc462d-c243-428f-9996-d551ad335387" />
