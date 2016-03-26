# Software Requirements Specification
 
## Project Information
* Name: Project 'Hands'
* Team
  * Netanel Draiman
  * Dan Draiman
  * Ihab Zhaika
  * Ruby Lichtenstein

### Related Documents
* [Statement of Work](https://github.com/Nexxado/ProjectHands/raw/master/documents/Statement.of.Work.pdf)
* [Project Inception](../wiki/Inception)

<hr/>

## Table of Contents
  * [Introduction](#introduction)
    * [Goal](#goal)
    * [Scope](#scope)
    * [Glossary](#glossary)
    * [Overview](#overview)
  * [Use Cases](#use-cases)
    * [Actor & Stakeholder Table](#actor-and-stakeholder-table)
    * [Main Use-case diagrams](#main-use-case-diagrams)
    * [Use-case 1](#use-case-1)
    * [Use-case 2](#use-case-2)
  * [User Stories](#user-stories)
  * [Other / Non-functioanl Requirements](#other--non-functioanl-requirements)
    * [Hardware Requirements](#hardware-requirements)
    * [Software Requirements](#software-requirements) 
    * [Additional Requirements](#additional-requirements)
  * [User Interface Prototype](#user-interface-prototype)


## Introduction

### Goal

The application will allow the organization to document and manage Renovation Projects in an easy, user-friendly and efficient way.

In addition, the application will have an option to export data into an external file.

### Documentation Parameters
 
 * Amount of volunteers
 * Volunteers' details
 * Renovation project duration
 * Amount of money invested
 * What was renovated in the scope of the project
 * Renovation site address and details
 * Referrer to the renovation site

### Renovation Team Management

* Team chat room - per renovation team
    * Pin important information
    * Allow private messages ("Whisper")
* Team members' RSVP status
* Task list management and task assignment
* Required tools list
* Project schedule

<hr/>

## Scope

The application will be designed in Server-Client model

### Back-End
* Data persistence using a Database
* Chat system
* User verification
* User permissions (Admin, Team Manager, Volunteer, Guest)

### Front-End
* Calendar view showing all the scheduled projects
* User Signup system
* User Login system
* User profile (private \ public)
* View project information
* Chat system
* [Team Manager] Update project information

 
### System Limitations    
 
 * No money transfers (e.g. buying tools and construction materials)
 * No file transfers
 * System access requires devices capable of running web applications (e.g. smartphones, laptops etc)
 
 
### Performance and Reliability
 
 * User information will be accessible either to all registered users or only to site admin (depends on user preferences)
 * The application will be optimized for mobile devices as well as desktop/laptop computers

<hr/>

## Glossary


|    |  Term  |  Description | 
|----|----------------|-------|
| 1  | Volunteer  | A user with permission to join projects | 
| 2 | Team Manager  |  A user with all of volunteer's permissions as well as permissions to assign volunteers to project and updated project info | 
| 3 | Renovation Site |  Address and Info of the project site | 
| 4 | Owner |  Owner of the apartment/building of the renovation site  | 

<hr/>

## Overview

The rest of the document contains:
* Use-Case diagrams
* User Stories
* Other / Non-functioanl Requirements
* User Interface Prototype
* Requirements Table **(optional)**

## Use Cases
 

### Actor and Stakeholder Table

|   | Actor          | Interests | 
|---|----------------|-----------|
| 1 | Volunteer      | System signup, project signup | 
| 2 | Team Manager   | Managing projects pool and assigning volunteers to projects | 
| 3 | Owner          | Have his house/apartment renovated |  
| 4 | Guest          | Can view homepage containing organization information and can send sign up form to become a volunteer |

<hr/>


### Main Use-case Diagrams 

[[https://github.com/Nexxado/ProjectHands/blob/master/documents/SRS/main-use-case-diagram.updated.png|alt=main-uc-diagram]]

<hr/>


### Use-Case 1 

|  Subject  |   Description        |      
|-----------|----------------------|-------|
| Scenario Name                    | Volunteer Sign-up |
| Main Actor                       | Guest  | 
| Goal                             | Request to join the organization as a volunteer  | 
| Scope                            | Sign-up system  | 
| Description                      | A Guest will be able to request to join the organization as a volunteer. To do so, he must fill out a sign-up form and wait for approval  | 
| Trigger                          | Filling and Submitting a Sign-Up form  | 
| Prerequisites                    | None  | 
| Successful completion conditions | Form sent for review by Admin/Manager  | 
| Failure end conditions           | Missing required form parameters, Form failed to send  | 
| Scenario major success           | <ol><li>Guest presses "Sign-Up" button</li><li>Fills form with all the required parameters</li><li>Submits Form</li><li>Form sent successfully</li><li>Show explanation that sign-up requires approval and takes time</li></ol>  | 
| Extensions ( errors )            | Connection problem while submitting form  | 

<hr/>


### Use-Case 2 

|  Subject  |   Description        |      
|-----------|----------------------|-------|
| Scenario Name                    | Create Renovation Project |
| Main Actor                       | Admin | 
| Goal                             | Create project page with the project information and the assigned Team Manager | 
| Scope                            | System, Admin User, Team Manager User | 
| Description                      | Admin will fill out a Project Creation Form and Sumbit it to create a new Project in the system   | 
| Trigger                          | Filling and Submitting a Project Creation Form  | 
| Prerequisites                    | Must be logged in as an Admin User  | 
| Successful completion conditions | Project was created and added to System  | 
| Failure end conditions           | Missing required form parameters, Form failed to send  | 
| Scenario major success           | <ol><li>Admin presses "Create New Project" button</li><li>Fills form with all the required parameters <ul><li>Address</li><li>Referrer</li><li>Required tools</li><li>Project duration estimation</li></ul></li><li>Submits Form</li><li>Form sent successfully</li><li>Loads Project Info page for review</li></ul>  | 
| Extensions ( errors )            | Connection problem while submitting form  | 

## User Stories 

|   | User Story | Short Description |
|---|--------------------|-----------|
| 1 | Volunteer Login    | As a Volunteer, i wish to log into the system and view the projects im assigned to. |
| 2 | Create New Project | As Admin, i would like to create a new project info page to represent a renovation project that was referred to me. |
| 3 | Security           | All the personal information will be protected by a login system |

<hr/>

## Other / Non-functioanl Requirements

### Hardware Requirements
* Server
* Device with Web Accessibility

### Software Requirements
* MongoDB
* ExpressJS
* AngularJS
* NodeJS
* Twitter Bootstrap
* Web Development IDE (e.g. Brackets, Atom, Webstorm)

### Additional Requirements
* User friendly interface
* Protect sensitive user information
* Data export to external file

## User Interface Prototype

#### View a [Live Prototype](https://project-hands.herokuapp.com)

[[https://github.com/Nexxado/ProjectHands/blob/master/documents/SRS/homepage-wireframe.png|Homepage Wireframe]]
<hr/>
[[https://github.com/Nexxado/ProjectHands/blob/master/documents/SRS/profile-prototype.png|Profile Wireframe]]
 