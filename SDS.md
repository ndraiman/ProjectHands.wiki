# Software Design Specification

* [Introduction Document Goals](#introduction-document-goals)
* [Main Product Features & Capabilities](#main-product-features--capabilities)
* [Related Documentation](#related-documentation)
* [UML Modeling](#uml-modeling)
  * [Deployment Diagram](#deployment-diagram)
  * [CRC Cards & Class Diagrams](#crc-cards--class-diagrams)
  * [Sequence & State Diagrams](#behaviour--sequence-andor-state-diagrams)
* [Persistence](#persistence)
* [Non-functional Requirements](#non-functional-requirements)
* [Initial Test Plan](#initial-test-plan-optional)

## Introduction Document Goals

This document will outline in detail the software architecture and design for the Project 'Hands' web application.  This document will provide several views of the system's design in order to facilitate communication and understanding of the system.  It intends to capture and convey the significant architectural and design decisions that have been made for this project.

## Main Product Features & Capabilities

* **Persistent Database** - One of the primary requirements of the client is the ability to store & manipulate data.
* **Chat system** - Another primary requirement made by the client is the ability to send instant messages between project members and the ability to pin important information
* **Sign-up and Log-In system** - The web app is intended for the use of only the organization's volunteers, thus requires user verification 
* **Data Export** - for archiving and auditing purposes the web app will support data export into an external document
* **Dashboard** - present all the user's relevant data in a concise and easy to understand manner.

## Related Documentation

* [Risk Management] (../wiki/Risk-Management)
* [User Manual](../wiki/User-Manual)
* SDS Review Summary (link)

---

## UML Modeling
> In the following sections, for each UML diagram, need to explain each component and details on what risks does it answer for. (at least the main risks)

### Deployment Diagram
[[https://github.com/Nexxado/ProjectHands/blob/master/documents/SDS/Deployment%20Diagram.png|alt=deployment-diagram]]

* **Web Application** - the site itself which the Client (user) will be able to interact. including all the logic and GUI.
* **Server** - the Database server from an external site. e.g. Microsoft Azure. the inner DB are simply collections in Mongo.
* We have decided to go in that approach for the simplicity and fast response of this design. User will interact with site and site with Database (Pushing and Pulling data).
* **The Risk it handles:** Data Security. The user will only be able to access what the site introduce to him. the Database is separate and protected.

### CRC Cards & Class Diagrams

#### CRC Diagram

[[https://github.com/Nexxado/ProjectHands/blob/master/documents/SDS/CRC%20Diagram.png|alt=CRC-Diagram]]

#### Class Diagram

[[https://github.com/Nexxado/ProjectHands/blob/master/documents/SDS/Class%20Diagram.png|alt=Class-Diagram]]

> * its possible the 2 diagrams will contain somewhat the same data, its 2 different methods that can complement each other

### Behaviour : Sequence and/or State Diagrams

#### State Diagram

[[https://github.com/Nexxado/ProjectHands/blob/master/documents/SDS/State%20Diagram.png|alt=State-Diagram]]

#### Sequence Diagram

[[https://github.com/Nexxado/ProjectHands/raw/master/documents/SDS/Sequence.png|alt=Sequence-Diagram]]

> Sequence and\or State diagram describing the interaction between the different system's parts while performing some functionality

---

## Persistence

The data will be saved in a Mongo database structured in following collections:
* **Volunteers**
* **Renovations** - Each document in the Renovations collection will hold a relation to the volunteers assigned to it.
* **Chat_History** - Each document in the Chat_History collection will hold a relation to a Renovations document


## Non-functional Requirements

* The Sign-up\Login system will provide a layer of protections to users' sensitive information.
* The ability to export data to an external file directly solves the "Data Export" requirement.
* The Dashboard will provide a user friendly interface to access all the web app capabilities.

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