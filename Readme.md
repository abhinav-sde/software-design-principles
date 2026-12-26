# Software Design Principles & SOLID

Welcome to the Software Design Principles repository. This guide covers SOLID, core design principles, module design, UML, and API/persistence design used in SDE interviews.

## Table of Contents

### 1. Core Principles
- 1.1 [What is cohesion vs coupling?](#11-what-is-cohesion-vs-coupling)
- 1.2 [Composition over inheritance](#12-composition-over-inheritance)
- 1.3 [DRY, KISS, YAGNI](#13-dry-kiss-yagni)
- 1.4 [Law of Demeter](#14-law-of-demeter)

### 2. SOLID
- 2.1 [Single Responsibility Principle](#21-single-responsibility-principle)
- 2.2 [Open-Closed Principle](#22-open-closed-principle)
- 2.3 [Liskov Substitution Principle](#23-liskov-substitution-principle)
- 2.4 [Interface Segregation Principle](#24-interface-segregation-principle)
- 2.5 [Dependency Inversion Principle](#25-dependency-inversion-principle)

### 3. Dependency Management
- 3.1 [What is Inversion of Control?](#31-what-is-inversion-of-control)
- 3.2 [Dependency Injection vs Service Locator](#32-dependency-injection-vs-service-locator)

### 4. Module Design
- 4.1 [REP, CCP, CRP](#41-rep-ccp-crp)
- 4.2 [ADP, SDP, SAP](#42-adp-sdp-sap)

### 5. Persistence & APIs
- 5.1 [Repository pattern](#51-repository-pattern)
- 5.2 [What is CQRS?](#52-what-is-cqrs)
- 5.3 [API versioning strategies](#53-api-versioning-strategies)

### 6. Study Tracks in This Repo
- 6.1 [Topic index](#61-topic-index)

---

## 1. Core Principles

### 1.1 What is cohesion vs coupling?
- **Cohesion**: how strongly the parts of a module belong together. Aim high.
- **Coupling**: how much modules depend on each other. Aim low.

### 1.2 Composition over inheritance
- Build behavior by combining objects instead of deepening class hierarchies.
- Inheritance is for true substitutable "is-a" relationships.

### 1.3 DRY, KISS, YAGNI
- **DRY**: one authoritative representation of knowledge.
- **KISS**: simplest design that meets the requirement.
- **YAGNI**: do not add unused flexibility.

### 1.4 Law of Demeter
- Talk to immediate collaborators, not to nested internals of those collaborators.
- Reduces ripple effects when object graphs change.

[Back to Top](#table-of-contents)

---

## 2. SOLID

### 2.1 Single Responsibility Principle
- A module should have one reason to change.
- Split persistence, business rules, and presentation when they change for different actors.

### 2.2 Open-Closed Principle
- Open for extension, closed for modification.
- Add new behavior through new types, strategies, or plugins.

### 2.3 Liskov Substitution Principle
- Subtypes must honor the base contract.
- A classic violation is a Square that breaks Rectangle width/height assumptions.

### 2.4 Interface Segregation Principle
- Clients should not depend on methods they do not use.
- Prefer small role interfaces over fat interfaces.

### 2.5 Dependency Inversion Principle
- High-level policy depends on abstractions. Low-level details implement those abstractions.
- DIP is the principle. Dependency Injection is one technique that applies it.

[Back to Top](#table-of-contents)

---

## 3. Dependency Management

### 3.1 What is Inversion of Control?
- Framework or container controls object creation and lifetime.
- Application code receives collaborators instead of constructing them.

### 3.2 Dependency Injection vs Service Locator
- **DI**: dependencies are passed in through constructors, methods, or properties. Explicit and testable.
- **Service Locator**: code asks a global registry for services. Hides dependencies and complicates tests.

[Back to Top](#table-of-contents)

---

## 4. Module Design

### 4.1 REP, CCP, CRP
- **REP**: reuse and release granules should match.
- **CCP**: classes that change together stay together.
- **CRP**: classes reused together stay together.

### 4.2 ADP, SDP, SAP
- **ADP**: package dependency graph stays acyclic.
- **SDP**: depend in the direction of stability.
- **SAP**: stable packages should be abstract.

[Back to Top](#table-of-contents)

---

## 5. Persistence & APIs

### 5.1 Repository pattern
- Collection-like interface over persistence.
- Domain code stays independent of SQL, ORM, or remote APIs.

### 5.2 What is CQRS?
- Command Query Responsibility Segregation splits write models from read models.
- Useful when reads and writes have different scale, shape, or consistency needs.

### 5.3 API versioning strategies
- URI versioning (`/v1/orders`), header versioning, or media-type versioning.
- Keep additive changes backward compatible and retire old versions on a published schedule.

[Back to Top](#table-of-contents)

---

## 6. Study Tracks in This Repo

### 6.1 Topic index
- [SOLID Principles](./SOLID%20Principles/)
- [Core Design Principles](./Core%20Design%20Principles/)
- [Object Relationships](./Object%20Relationships/)
- [Package / Module Design](./Package%20%20Module%20Design%20Principles%20%28Robert%20C.%20Martin%29/)
- [UML Diagrams](./UML%20Diagrams/)
- [Interview Questions](./Interview-Questions.md)

[Back to Top](#table-of-contents)

---

Personal Project by Abhinav Jha
