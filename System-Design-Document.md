## Table of Content 
1. [Introduction](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#introduction)
   1. [Purpose of the system](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#purpose-of-the-system)
   2. [Design goals](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#design-goals)
   3. [Definition, acronyms and abbreviations](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#definitions-acronyms-and-abbreviations)
   4. [References](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#references)
   5. [Overview](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#overview)
2. [Current software architecture](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#current-software-architecture)
3. [Proposed software architecture](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#proposed-software-architecture)
   1. [Overview](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#overview-1)
   2. [Subsystem decomposition](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#subsystem-decomposition)
   3. [Hardware/software mapping](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#hardwaresoftware-mapping)
   4. [Persistent data management](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#persistent-data-management)
   5. [Access control and security](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#access-control-and-security)
   6. [Global software control](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#global-software-control)
   7. [Boundary conditions](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#boundary-conditions)
4. [Subsystem services](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#subsystem-services)
5. [Glossary](https://github.com/furkankaradas/Wysiwyg/wiki/System-Design-Document#glossary)

***
## Introduction
#### Purpose of the system
Our Project aim is to provide a basic way for employees who wants to find daily work especially students.
#### Design Goals
Our project is a mobile application that gives daily job advertisements and used by daily employees and companies. The specific implementations of the project can be found in this iteration and past.
#### Definitions, acronyms, and abbreviations
**Sign Up:** The employee or employer will be able to create a profile. <br>
**Log In:** The employee will be able to enter the application with an account which was created before. The employer's tax number must be verified for enter the system. <br>
**Add/View Jobs:** The employer can add job advertisement to the system. The employee can see the active works. <br>
**Company/Employee Profile:** The employer/employee would be able to see the profile. <br>
#### References
Object-Oriented Software Engineering Using UML, Patterns, and Java, Bernd Bruegge and Allen H. Dutoit (Third Edition)
#### Overview
Our project is a platform where people can find daily jobs and earn money according to their needs. Both employee and employer must fill criteria about the job. Criterias are considered and they are matched by system.
## Current software architecture
Like in most software, we also used three-tier architecture. The presentation tier is a component for users. Users directly interact with our mobile application. Logic tier translates user actions at the mobile application (which is presentation tier) to the functionality that drives application behavior. The data tier stores the application data (in this case, employee information, company information, and job information).

![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/Untitled%20Diagram%20(1).jpg)
## Proposed software architecture
#### Overview
In our project data recording and control will be created by processing specific protocols. The Employee and Company information will be saved in the database and used by the admin. In the software part, applications like back4app and Android studio will be used. In the background as well as in the background data will be used in a safe and efficient way.
#### Subsystem decomposition
![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/Subsystem%20Decomposition1.jpg?raw=true)
#### Hardware/software mapping
![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/HW_SW1.jpg?raw=true)
#### Persistent data management
Any information entered by users will be saved in the database and kept with Back4app. User information or company information or any required information will be drawn from the database in Back4app in the same way. User information or company information will be checked when necessary. Data management will be provided only by admin.
#### Access control and security
Each employee and employer has separate accounts that are protected by user entries and passwords. If you want to open an employer account, you must enter the tax number given to you by the government. Once the tax number has been verified, it will be activated account in the system. Thus, it has been aimed to increase the level of trust between employer and employee.

#### Global software control
Back4App is an open source backend that uses Parse framework and helps developers build scalable and extensible applications at a much more rapid pace. It is a fully managed backend platform comprising Automated Provisioning and Scaling of Parse Server Applications, App Migration, Web-Based Management Tools, Reliability, Backup and Recovery, 24/7 Monitoring and Alerting, Expert Support, and many other valuable features. One of the key merits of Back4App is that it allows you to customize and optimize each app differently. Therefore our software controls handled by checked Back4App.
#### Boundary conditions
For employer account, the tax number of the employer must be entered into the system and verified. Once these conditions are fulfilled, employer account is activated and can place a job advertisement. Thus, the system is limited.
## Subsystem services
In this section, we will the describe subsystems of our project. Our project has two subsystems: client and server sides. In client side, the user will interact with the system. When user enters login or register information in the application, client will send the login request to the server and the user will be logged in the system. In server side, entire data of client will be taken from the server.
## Glossary