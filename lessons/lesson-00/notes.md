# Lesson 0 Notes

## What I Learned

This lesson completely changed how I think about design patterns.

Before today, I thought design patterns were "best practices" that should be used whenever possible. I now understand that they exist to solve specific problems caused by changing requirements.

The first implementation of the payment system was not wrong. It was the correct solution for the requirements at that time.

As the business grew and more payment methods were added, the code became harder to modify. The problem wasn't the `if-else` statements themselves—it was the increasing cost of making changes.

I also learned the difference between implementation, software design, and software architecture.

### Implementation

Implementation is writing code to solve a problem.

Example:

* Writing a function
* Implementing an algorithm
* Fixing a bug

### Software Design

Software design is deciding how code should be organized.

Examples:

* Should this be one class or several?
* Should responsibilities be separated?
* How should different parts communicate?

### Software Architecture

Architecture is the high-level structure of an entire system.

Examples:

* Monolith vs Microservices
* Database selection
* API style
* Service boundaries

## Important Principles

* Keep solutions simple.
* Don't optimize for imaginary future requirements.
* Refactor when change becomes expensive.
* Good software evolves over time.

## Quotes Worth Remembering

> Every abstraction must earn its place.

> Good software is software that is easy to change.

> Requirements drive design.

## Questions I Still Have

* How do experienced engineers know the right time to refactor?
* How can we measure when code has become difficult to maintain?
* How do we balance simplicity with future flexibility?
