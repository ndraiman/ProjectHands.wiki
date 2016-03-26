# Software Design Specification

## Introduction Document Goals
> Describe the main goals of this document's sections

This document will outline in detail the software architecture and design for the Project 'Hands' web application.  This document will provide several views of the system's design in order to facilitate communication and understanding of the system.  It intends to capture and convey the significant architectural and design decisions that have been made for this project.

## Main Product Features & Capabilities
> List product features in planned-implementation order according to the risks involved with not implementing those features.

* **Persistent Database** - One of the primary requirements of the client is the ability to store & manipulate data.
* **Chat system** - Another primary requirement made by the client is the ability to send instant messages between project members and the ability to pin important information
* **Sign-up and Log-In system** - The web app is intended for the use of only the organization's volunteers, thus requires user verification 
* **Data Export** - for archiving and auditing purposes the web app will support data export into an external document

## Related Documentation

* Risk Management (link)
* [User Manual](../wiki/User-Manual)
* SDS Review Summary (link)

---

## UML Modeling
> In the following sections, for each UML diagram, need to explain each component and details on what risks does it answer for. (at least the main risks)

### Deployment Diagrams
> At least 1 UML diagram describing the physical parts of the product and the way they interact 

[[https://github.com/Nexxado/ProjectHands/blob/master/documents/SDS/Deployment%20Diagram.png|alt=deployment-diagram]]

### CRC Cards & Class Diagrams
> Diagram consisting of a at least 3-4 CRC cards for the main classes identified in the product
for each class list its main responsibilities and the relation between the classes 

[[https://github.com/Nexxado/ProjectHands/blob/master/documents/SDS/CRC%20Diagram.png|alt=CRC-Diagram]]

> Diagram describing the main relations between the classes - detail only public methods

[[https://github.com/Nexxado/ProjectHands/blob/master/documents/SDS/Class%20Diagram.png|alt=Class-Diagram]]

>> * its possible the 2 diagrams will contain somewhat the same data, its 2 different methods that can complement each other

### Behaviour : Sequence and/or State Diagrams
> Sequence and\or State diagram describing the interaction between the different system's parts while performing some functionality

---

## Persistence
> Describe how data is saved in the system, how files are created and their structure.
> If using relational DB, Provide initial planning of tables and their relations (even for MongoDB?)

## Non-functional Requirements
> Describe in a few sentences how the offered design answers these requirements 

## Initial Test Plan (optional)
> Explain which parts of the system are planned to be tested and why its enough
Explain how those tests are going to be performed
Describe unit testing (for individual but meaningful parts), integration testing, functionality testing, useability testing.
Try and connect the testing to the requirements made in the SRS document.
Explain how you're planning to follow up on errors found in the tests 

> Exmaple Structure:
* Planned Unit Testing - what is the test, test development, frequency of testing
* Planned System Testing - same as above
* Planned Useability / UX testing
* How errors are going to be handled when found

---
---
---
> # Not in this page:
>> ## Risk Management
>>> Plan a risk management plan - table containing each risk, its severity, probability, which steps were taken to avoid lower the chance, what will you do if the risk happens.

>>> For **Main Risks**, deeper explanation is required and\or how the prototype for the framework helps handling this risk.

>> ## User Manual
>>> Provide at least main Chapters for the user manual document