# Lesson 0 – Why Design Patterns Exist

## Objective

Understand why software design patterns exist before learning any individual pattern.

This lesson focuses on the evolution of software rather than on specific design patterns. The goal is to understand how changing business requirements gradually increase the complexity of software and why refactoring becomes necessary.

## Business Scenario

We were asked to build a simple payment processing system for **FoodExpress**.

Initial requirements:

* Support only Credit Card payments.
* Ship the feature as quickly as possible.

As the business grew, new requirements were introduced:

* PayPal
* UPI
* Apple Pay
* Google Pay
* Gift Cards
* Cryptocurrency

The original implementation worked perfectly for the initial requirements but became increasingly difficult to modify as the business evolved.

## Key Learnings

* Software should solve today's business problem.
* Overengineering is just as harmful as underengineering.
* Good software is not software that is easy to write.
* Good software is software that is easy to change.
* Requirements evolve continuously, and software must evolve with them.
* Refactoring is a normal part of software development, not a sign that the original code was "bad."

## Key Takeaways

* Start simple.
* Let requirements drive design.
* Every abstraction has a cost.
* Every abstraction must earn its place.
* Design patterns exist to make future changes easier—not to make code look sophisticated.

## Biggest Surprise

The biggest insight from this lesson was realizing that code usually doesn't become bad because it was written poorly—it becomes difficult because the business evolves.

## Lesson Summary (One Sentence)

> Software design is the art of making future changes inexpensive without introducing unnecessary complexity today.
