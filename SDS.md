## Introduction Document Goals:
In this document we will describe in detail the software architecture and project design using the use cases and requirements we have described, in order to provide multiple views on system design.
This document will help us improve the communication between the components and understand the system better . 
   
**The main goals of architecture-design page are:**
* Determine an anchor for the system in the pre-exercise stage.
* Planning and preparation for the system - for proper and efficient implementation.
* Help with splitting and understanding tasks.
* Risk management and priorities.
* Checking the integrity of the software design.
* Preparing a clear and orderly structure for the code.

# UML Modeling
* Deployment Diagram:

![](https://github.com/netalrev/Educational-Center/blob/main/Deployment%20Diagram.jpeg?raw=true)

The diagram describes the connection between front-end and back-end.
---
* Class Diagram:

![](https://github.com/netalrev/Educational-Center/blob/main/Class%20Diagram.png?raw=true)

This class diagram describes how the classes are connected to each other, what functions and attributes each one of them has.
---
* Add Activity Sequence Diagram:

![](https://github.com/netalrev/Educational-Center/blob/main/Seq%20Diagram.JPG?raw=true)

* Register Sequence Diagram:

![](https://github.com/netalrev/Educational-Center/blob/main/Seq2%20Diagram.JPG?raw=true)

In this sequences we describe few of our main functions that are needed in the website.
---
---
# Risk Assessment:
[Risk Assesment page](https://github.com/netalrev/Educational-Center/wiki/Risk-Assessment)
| # | Risk | Probability | Severity | Steps to reduce risk | Response |
| --- | --- | --- | --- | --- | --- |
| 1 | Data-base storage is full | Medium | High | Delete unnecessary activities from the data-base. We will try to minimize the size of the files at the data-base | We'll notify the association of the situation and ask them to acquire more storage |
| 2 | New Organization – Unknown design fundamentals  | Medium | Low | Have a meeting with the client regarding the design and fully understand. We also designed a logo to work with temporarily | - |
| 3 | Time shortage | Medium | High | Work with an agile method, assign a scrum master and hold stand-up meetings every morning to get updated with the teammates. Work on short sprints – two weeks | - |
| 4 | Late features updates, not fully defined requirements for features | High | Medium | Keep the client updated with the progress of the product, every two weeks. Be agile and prepared for changes | Discuss with the client if the changes are possible and if they are, implement them quickly to avoid time issues |
| 5 | New technologies and unfamiliar environments | High | High | Split the work between the team and maximize production | Learn new technologies and study tutorials |
---
# Initial Test Planning:
* Check accessing from different Mobile Phones and PC Browsers to make sure that the design is responsive.
* Try to store a large size of information in our DB to see how we store it effectively.
* Access as an admin in order to check that all the admin features are working correctly.
* Access as a content supplier in order to check it's functions.
* Access as a user in order to Check to check it's functions.
---
