## Table of Content
1. [Introduction](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#introduction)
   1. [Purpose of the system](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#purpose-of-the-system)
   2. [Scope of the system](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#scope-of-the-system)
   3. [Objectives and success criteria of the project](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#objectives-and-success-criteria-of-the-project)
   4. [Definitions, acronyms, and abbreviations](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#definitions-acronyms-and-abbreviations)
   5. [References](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#references)
   6. [Overview](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#overview)
2. [Current System](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#current-system)
3. [Proposed System](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#proposed-system)
   1. [Overview](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#overview-1)
   2. [Functional requirements](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#functional-requirements)
   3. [Non functional requirements](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#non-functional-requirements)
      1. [Usability](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#usability)
      2. [Reliability](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#reliability)
      3. [Performance](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#performance)
      4. [Supportability](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#supportability)
      5. [Implementation](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#implementation)
      6. [Interface](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#interface)
      7. [Packaging](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#packaging)
      8. [Legal](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#legal)
   4. [System models](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#system-models)
      1. [Scenarios](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#scenarios)
      2. [Use case model](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#use-case-model)
      3. [Object model](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#object-model)
      4. [Dynamic model](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#dynamic-model)
      5. [User Interface](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#user-interface)
4. [Glossary](https://github.com/furkankaradas/Wysiwyg/wiki/RAD-Document#glossary)

***

## Introduction
#### Purpose of the system
Our Project aim is to provide a basic way for employees who wants to find daily work especially students.

#### Scope of the system
Our project is a mobile application that gives daily job advertisements and used by daily employees and companies. The specific implementations of the project can be found in this iteration and past.

#### Objectives and success criteria of the project
Both employee and employer must fill criterias about job. Criterias are considered and they are matched by system. After matching completion, system sends notification. The employee will approve or denied job. For instance, if job is approved by employee, information appears on employer profile. Our application’s other feature is that they will rate each other. Also, we intend to add optinal features and create convenient application.

#### Definitions, acronyms, and abbreviations
**Sign Up:** The employee or employer will be able to create a profile. <br>
**Log In:** The employee will be able to enter the application with an account which was created before. The employer's tax number must be verified for enter the system. <br>
**Add/View Jobs:** The employer can add job advertisement to the system. The employee can see the active works. <br>
**Company/Employee Profile:** The employer/employee would be able to see the profile. <br>
#### References
Object-Oriented Software Engineering Using UML, Patterns, and Java, Bernd Bruegge and Allen H. Dutoit (Third Edition)

#### Overview
Our project is a platform where people can find daily jobs and earn money according to their needs. Both employee and employer must fill criterias about job. Criterias are considered and they are matched by system. 

## Current System
No system is in place. We are developing an application via android studio for now. At the end of the project we will now install the app store or access the application from the apk in web site.
## Proposed System
#### Overview
This section provides a functional overview of our project. This will again be properly be divided into functional requirements and non functional requirements.
#### Functional requirements 
* People and companies will sign up to the system. Every person and company will have a profile.
* Personal profiles include general information about the employee and criteria to find appropriate jobs.
* Company profiles include general information about the company.
* Companies will also have another page, they will be able to publish open jobs and the information about these jobs on that page.
* Once the person has filled out her/his profile, she/he will be able to see the jobs that suit her/him on his home page.
* When the person applies to one of the job offers, the company will be notified. If the company approves the application, the system will match them and the notification will be sent to both sides.
* After the job is completed, both sides can vote for each other.
* Employees and companies will have a history page to see old jobs and also their current matched jobs. This page will also allow them to cancel the job offers or edit them.

#### Non functional requirements
* Usability: It will have a design that the user can use without difficulty and can easily understand the functions of the system. The explanations will guide the user in a clear and appropriate way.
* Reliability: Users will receive fewer errors and their data/information will be in safe.
* Performance: Software will be more efficient and execute more rapidly.
* Supportability: We will use frameworks to control design, so it will improve supportability. 
* Implementation: We will use java for implementation and development for project.
* Interface: The Androis Studio is used for interface. It will be an interface design that users can easily manage.
* Packaging: The packing process will be on the internet, Back4app will provide this working.
* Legal: There will be no violation of any legal rule. When necessary, the details of the related persons will be discussed legally and the project will be presented in the most legal way.


#### System models 
###### Scenarios
###### Use case model
![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/UML.png?raw=true)
###### Object model
![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/classDiagram.jpg?raw=true)    

###### Dynamic model
1. Sequence Diagrams
![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/CompanySequenceDiagram.png?raw=true)


![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/EmployeeSequenceDiagram.png?raw=true)


![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/SystemSequence.png?raw=true)

2.Activity Diagrams

![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/Untitled%20Diagram.jpg?raw=true)

###### User Interface
![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/UI%20sketchs/349C41FF48F74F90B8D7CB0CD0D0DD2E.jpg)
![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/UI%20sketchs/7C1670506F6A432B964EE305089C720F.jpg)
![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/UI%20sketchs/B95DBE75D8F24FEE96C7194D28FF2532.jpg)
## Glossary



***
