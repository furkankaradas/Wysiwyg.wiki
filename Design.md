## Table of Contents
* [Vision Statement](https://github.com/furkankaradas/Wysiwyg/wiki/Design#vision-statement)
* [Domain Analysis](https://github.com/furkankaradas/Wysiwyg/wiki/Design#domain-analysis)
  * [Introduction](https://github.com/furkankaradas/Wysiwyg/wiki/Design#a-introduction)
  * [General Knowledge About The Domain](https://github.com/furkankaradas/Wysiwyg/wiki/Design#b-general-knowledge-about-the-domain)
  * [Companies, Employees and System](https://github.com/furkankaradas/Wysiwyg/wiki/Design#c-companies-employees-and-system)
* [UML Use Case Diagram](https://github.com/furkankaradas/Wysiwyg/wiki/Design#uml-use-case-diagram)
* [Key Use Cases](https://github.com/furkankaradas/Wysiwyg/wiki/Design#key-use-cases)
* [UI Sketches](https://github.com/furkankaradas/Wysiwyg/wiki/Design#ui-sketches)
* [UML Diagram](https://github.com/furkankaradas/Wysiwyg/wiki/Design#uml-diagram)
* [Architecture](https://github.com/furkankaradas/Wysiwyg/wiki/Design#architecture)
  * [Backend](https://github.com/furkankaradas/Wysiwyg/wiki/Design#backend)
  * [Frontend](https://github.com/furkankaradas/Wysiwyg/wiki/Design#frontend)
  * [Database](https://github.com/furkankaradas/Wysiwyg/wiki/Design#database)
  * [Deployment](https://github.com/furkankaradas/Wysiwyg/wiki/Design#deployment)

## Vision Statement
Our Project aim is to provide a basic way for employees who wants to find daily work especially students. Both employee and employer must fill criterias about job. Criterias are considered and they are matched by system. After matching completion, system sends notification. The employee will approve or denied job. For instance, if job is approved by employee, information appears on employer profile. Our application’s other feature is that they will rate each other. Also, we intend to add optinal features and create convenient application. 

## Domain Analysis
####  A. Introduction
This domain analysis contains detailed information about an application that matches employees and companies with daily jobs. This information will guide about how to develop the application's background and user interface.
     

####  B. General Knowledge About The Domain
* People and companies will sign up to the system. Every person and company will have a profile.
* Personal profiles include general information about the employee and criteria to find appropriate jobs.
* Company profiles include general information about the company.
* Companies will also have another page, they will be able to publish open jobs and the information about these jobs on that page.
* Once the person has filled out her/his profile, she/he will be able to see the jobs that suit her/him on his home page.
* When the person applies to one of the job offers, the company will be notified. If the company approves the application, the system will match them and the notification will be sent to both sides.
* After the job is completed, both sides can vote for each other.
* Employees and companies will have a history page to see old jobs and also their current matched jobs. This page will also allow them to cancel the job offers or edit them.
     

#### C. Companies, Employees and System
Potential employees are mostly students. But also people who need a daily job will be able to use this application. Any kind of reliable company can use this application. The system will do matching, ensuring safety and sending notifications.


## UML Use Case Diagram
![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/UML.png?raw=true)
## Key Use Cases
#### Criteria
 1. User(Employee) registers to the system
 2. Enter necessary information(personal information, areas of interest, work history, etc.) into the system
 3. (Optinal) User(Employee) can add new information if necessary
 4. (Optinal) User(Employee) can edit created information if necessary
 4. (Optinal) User(Employee) can delete created information if necessary
#### Job
 1. User(Employee) clicks on Home tab
 2. Home screen shows list of matching jobs
 3. User(Employee) can click on any job and see the details of these jobs
 4. User(Employee) can apply a job.
 5. User(Employee) can cancel the matched job.
#### Vote
 1. Both employees and companies can vote for each other at the end of job.
#### Send Notification
 1. When both employees and companies can apply/reject the job, system send notification both sides.
#### Company Worker Match
 1. The necessary information from employees and companies is evaluated by the system and displayed on the screens of both parties.
#### Job Advertisement
 1. User(Company) registers to the system
 2. User(Company) can create a new job advertisement
 3. User(Company) can edit the created advertisement
 4. User(Company) can delete the created advertisement
#### Show Employee List
 1. Home screen shows list of employee on the match job
#### Reject Matching Job
 1. After the job is matched, company may reject the employee when there is a problem with the employee.

## UI Sketches
![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/UI%20sketchs/349C41FF48F74F90B8D7CB0CD0D0DD2E.jpg)
![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/UI%20sketchs/7C1670506F6A432B964EE305089C720F.jpg)
![](https://github.com/furkankaradas/Wysiwyg/blob/master/Documents/UI%20sketchs/B95DBE75D8F24FEE96C7194D28FF2532.jpg)

## UML Diagram

![](https://github.com/furkankaradas/Wysiwyg/tree/master/Documents/UI%20sketchs/classDiagram.jpg)
    
## Architecture
#### Backend
* Java
#### Frontend
* Android Studio
#### Database
* Back4app
#### Deployment
* Android Emulator
* Google Play Store