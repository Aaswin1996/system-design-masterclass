# Lesson 0 Reflection

## Reflection Questions

### 1. Why was the original implementation the correct one?

The original implementation satisfied the business requirements at that point in time and allowed the team to ship quickly. Adding abstractions for problems that did not yet exist would have introduced unnecessary complexity.

---

### 2. When did it stop being the correct design?

It stopped being the right design when the payment module became a frequent point of change. As more payment methods were introduced, modifying the same function repeatedly increased maintenance effort and the risk of introducing bugs.

---

### 3. Why shouldn't we use complex architecture from Day 1?

Every abstraction has a maintenance cost. If there is only one payment method, introducing factories, strategies, or dependency injection only increases complexity without providing any immediate benefit. Architecture should be driven by current requirements while leaving room for reasonable future evolution.

---

### 4. Complete the sentence:

**Good software design is about satisfying today's business requirements while making likely future changes inexpensive without adding unnecessary complexity today.**

---

### 5. What's the difference between writing code and designing software?

Writing code is implementing a solution.

Designing software is deciding how that solution should be organized so it remains understandable, maintainable, testable, and adaptable as requirements evolve.

Architecture operates at an even higher level by deciding how the entire system is structured.

---

## What I Initially Misunderstood

I previously believed that using more design patterns automatically meant better software design.

I now understand that unnecessary abstractions can make software harder to understand and maintain.

---

## My Biggest Takeaway

Software design is fundamentally about managing change rather than writing clever code.

---

# Lesson 0 Glossary

| Term                  | Definition                                                                                                      |
| --------------------- | --------------------------------------------------------------------------------------------------------------- |
| Technical Debt        | The future cost created by choosing a simpler or faster solution today.                                         |
| Maintainability       | How easily software can be understood, modified, and supported over time.                                       |
| Extensibility         | The ability to add new functionality with minimal impact on existing code.                                      |
| Coupling              | The degree to which components depend on one another. Lower coupling generally makes software easier to change. |
| Refactoring           | Improving the internal structure of code without changing its external behavior.                                |
| Software Design       | Organizing code so it is understandable, maintainable, testable, and adaptable.                                 |
| Software Architecture | The high-level structure of a software system, including major components and their interactions.               |
| Overengineering       | Adding unnecessary complexity before there is a proven need for it.                                             |
| YAGNI                 | "You Aren't Gonna Need It"—don't build functionality until there is a real requirement for it.                  |
| Code Smell            | A symptom that may indicate deeper design or maintainability issues. A code smell is not necessarily a bug.     |
