# Piece of Work
## Team Members
Elif Başak KOÇ, Merve TALAKACI, Kenan ÖZÜTEMİZ, Furkan KARADAŞ
## Table of Contents
* [Vision Statement](https://github.com/furkankaradas/Wysiwyg/wiki/Requirements#vision-statement)
* [Domain Analysis](https://github.com/furkankaradas/Wysiwyg/wiki/Requirements#domain-analysis)
* [UML Use Case Diagram](https://github.com/furkankaradas/Wysiwyg/wiki/Requirements#uml-use-case-diagram)
* [Key Use Cases](https://github.com/furkankaradas/Wysiwyg/wiki/Requirements#key-use-cases)
* [UI Sketches](https://github.com/furkankaradas/Wysiwyg/wiki/Requirements#ui-sketches)
* [Architecture](https://github.com/furkankaradas/Wysiwyg/wiki/Requirements#ui-sketches)
  * [Backend](https://github.com/furkankaradas/Wysiwyg/wiki/Requirements#backend)
  * [Frontend](https://github.com/furkankaradas/Wysiwyg/wiki/Requirements#frontend)
  * [Database](https://github.com/furkankaradas/Wysiwyg/wiki/Requirements#database)
  * [Deployment](https://github.com/furkankaradas/Wysiwyg/wiki/Requirements#deployment)

## Vision Statement
Our Project aim is to provide a basic way for employees who wants to find daily work especially students. Both employee and employer must fill criterias about job. Criterias are considered and they are matched by system. After matching completion, system sends notification. The employee will approve or denied job. For instance if job is approved by employee, information appears on employer profile. Our application’s other feature is that they will rate each other. Also we intend to add optinal features and create convenient application. 

## Domain Analysis
   ###  A. Introduction
This domain analysis contains detailed information about an application that matches employees and companies with daily jobs. This information will guide about how to develop the application's background and user interface.
     

   ###  B. General knowledge about the domain
* People and companies will sign up to the system. Every person and company will have a profile.
* Personal profiles include general information about the employee and criteria to find appropriate jobs.
* Company profiles include general information about the company.
* Companies will also have another page, they will be able to publish open jobs and the information about these jobs on that page.
* Once the person has filled out her/his profile, she/he will be able to see the jobs that suit her/him on his home page.
* When the person applies to one of the job offers, the company will be notified. If the company approves the application, the system will match them and the notification will be sent to both sides.
* After the job is completed, both sides can vote for each other.
* Employees and companies will have a history page to see old jobs and also their active jobs. This page will also allow them to cancel the job offers or edit them.
     

   ### C. Companies, Employees and System
Potential employees are mostly students. But also people who need a daily job will be able to use this application. Any kind of reliable company can use this application. The system will do matching, ensuring safety and sending notifications.


## UML Use Case Diagram
![](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagramnewww.png#R5VxZd5s4FP41fkwOYhM8Jk5mO20nM%2BmZtvPSg41s02DLA3Jj99eP2NEVjolDLLnpQ4ouQpjvLrobjKzxcvtrEqwX72lI4pFphNuRdTMyTeR5mP%2BXUXYlBSO%2FoMyTKCxpDeE%2B%2BkFKolFSN1FIUmEiozRm0VokTulqRaZMoAVJQh%2FFaTMai3ddB3MiEe6nQSxTP0UhWxRUz8QN%2FTcSzRfVnZFbPt8yqCaXT5IugpA%2BtkjW7cgaJ5Sy4mi5HZM4Q6%2FCpbjulz1n6x%2BWkBXrc8G%2FX8d%2F%2Feeku5uvn3%2F%2FcHexsfw%2FJxe%2BUyzzPYg35ROXv5btKggSulmFJFvFGFnXj4uIkft1MM3OPnKuc9qCLWM%2BQvywXI4kjGz3%2FlBUPz4XHEKXhCU7PqW84KLifSkzF345fmwYgL2StmiB7zklMSiZPq%2FXbnDhByU0z4HJ0A8mT0TJlEFy%2FA6QMHotkNBhjLgOrLPDzTK%2BmjKacCQyDCKub%2B%2BCCYnvaBqxiK74lAlljC75hDg7cR1MH%2BY5wmMaZ9fx1axZ%2Fq%2B1xlUczbNrGQVw0w2LoxUZ10bCGIYHpsgDW%2BaB1cEC99U4YL49FmBDLx7YMg%2FudykjyzfACUfghOOqZoUlsWKccLOcRIHEDL4cdynIYcsdpOsCtVm0zaz9EMghV5RhZMjIdW54r4acLSF3G0ZML9Qs0xZR65C306KGO8yvGywzLGKWP3R7FK2m8SYkNXEuTClHAPAWpFDPaxtBVuFV5vlyGl0Tfuo6DNJF7pmg4nTpZnvZaBuxz9UZfvwlsweXrumU45ttaSDywa41uON6xHEjiWBBSCj504Cf%2FHnoJpmSg4q7l%2FHGpSUy3iuGCYkDFn0X79%2FF5XLlOxrxX9bIExa1EAM5KX52eVHb0YbrAK8A%2BWAhFiRzwp5YqJpIZ7OUCHNyuawROV5UHdnvvwpDvfQbARwtpFi%2FHVcC7YbEXAX0wq12garIoCN%2BOi1uZ2wXjUtc28LCNvqe9WzbyDmX7IrlLOxUhC%2Fts81i%2BWjXHr26qTWNwiYdFP5T2%2BTadtbLHmmUTWDc69BNJ6PsnbGetHQEPa0fjS48SxOUCL2jQugdENIi60ihd0COCEGXRgOhd%2BV4%2BQ860WtHBUbIdhRvqK4c2GpvKAZU30JkTr4VAWWqtfTZWxGI9m0oJzpopZwA0F7CGpfNdwWPDfvVaSXRrBpxNUEVxTl2EzEdsBDM1%2B0RV864YNeats4mpE%2F84D33aSS7WPH0utBVIzsbXWgHL087Zmcv8jBh4MB6YF%2BRR0AUXVgz08FCy0H1uyjN7k1n%2FM83Okn1cqKkbc9S7UXJ4dbVeh3vCvQ0Aw8aR%2BXg%2BRJ4f5Nv2XObhnb%2BOzQMrupMIpYdeO1AcwxPNNKqRQ6ftU%2BKcf%2Bd%2BGAKEQuJk0vDVpxFxH0TKthX4RjAPMjRpR0XZGZMDUs7%2BJzd1XbcdipnFSupNtogqXRsYtuGVTKYltBBJOXC2fmI5KXpggIQVppOUCOutcNZiZl9rLzCZKqO8irHVuOEBLoVei0sstpS3TaE5YhKv7Yh294jgMpQk0MpHdsKHFuMB7o6LU%2BKmyfHA%2FfchnPKB8qiGd8C8u5JrUC0YByPVYMoe4tjulwHK760m%2B%2FGk4Qf5ZvuJ5o8kESmvw%2FYdCGT9UIeqr2rXHxlY%2FkP1U3p4RajGjRf9iQ%2Fkq28w7CMKKCTkDT6EUzyCZlHVpYj%2BGzneuTcZPhtGE0LBzCHs3QfYzJjHV5l0Vadcm5Eq%2FnHbHBzYQ%2BUrqr8j%2BoFGOSYEux2B%2Bywp2U42Ls6uKCcNt71iq6IiP7epo9mqHsD1B6etd%2B36WBJRXtptAgaOWBBoq%2F3DZzvnqW8ofxqX%2FZ0nilGnWWtZqQkIKteSzwkQPuKYkok6NgMGEyl2z376IYSofrViLcpQ4XToEqGEEh%2FHpuzgvVV2Jrw6jLU41XFU25n3S9hPC2QAwpfFUgdlD5bqQWD7wV7x3a0QFPYs%2F9qOPEzBzNhvo0FmXlRa7pmnlkVmr4VscSwfaVnZnQ4uexqK32OXA7JfKUbHSwYwjJfb5Yi8ZXYnv3Xw3G0q%2FDyc8RtvUvOSKl1cIF1QMf2pLn73hE%2BmSy9OAfQ5eWcysdBhlKD4kpf6zhXiyJnLe8XnOGcTct1THeEyIngOO9L1Ds9DC2%2B8u5EZLw4WaKt7a7TV5obb%2FhtEfPYojcGu8Cptba6fVe35iNNHjRrFYYvwNmq32BGHV%2FWqctkADm59JCyhD6Q6lstpaLOojgGpKriMOUwkfbnYKqawzIKw3gfT8TvTw3ABRiPoI6u2ZNWIRCSA5Tbetf56djw%2BrDzYfP9ucLYNJ%2Fxs27%2FBw%3D%3D)
## Key Use Cases

## UI Sketches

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