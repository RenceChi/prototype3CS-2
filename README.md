## Prototype Design Pattern

## 📖 Overview
This project demonstrates the **Prototype Design Pattern** using a Farm Animal simulation. The pattern is implemented with an `AnimalRegistry` to manage and clone standard prototype instances of various farm animals.

---

## ⚠️ Problem Statement
In our farm management simulation game, the system needs to spawn hundreds or even thousands of animals (Sheep, Cows, Horses) dynamically. 

Currently, instantiating these objects from scratch using the `new` keyword is computationally expensive and repetitive. Each animal requires complex initialization logic to set up default states, such as:
* Base physical attributes
* Standard diets
* Distinct sounds

Furthermore, when a player buys a "standard" animal from the store, we want to immediately provide them with an exact copy of that standard breed, occasionally tweaking minor properties (like giving a specific sheep a custom name or a horse a specific color). 

**The Objective:** We need a flexible, efficient system to create new animal instances by copying pre-configured templates rather than building them from the ground up every single time.

## UML Class Diagram

<img width="654" height="327" alt="image" src="https://github.com/user-attachments/assets/24bc462d-c243-428f-9996-d551ad335387" />
