# Table of Contents

* [Role Table](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#role-table)
* [Effort Table](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#effort-table)
* [Requirements](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#requirements)
  * [Functional requirements](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#functional--requirements)
  * [Non Functional requirements](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#non-functional--requirements)
* [Use-case diagrams](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#use-case-diagrams)
  * [Use-case diagram for FR1](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#use-case-diagram-for-fr1)
  * [Use-case diagram for FR3](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#use-case-diagram-for-fr3)
  * [Use-case diagram for FR5](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#use-case-diagram-for-fr5)
  * [Use-case diagram for FR7](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#use-case-diagram-for-fr7)
  * [Use-case diagram for FR8](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#use-case-diagram-for-fr8)
  * [Use-case diagram for FR10](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#use-case-diagram-for-fr10)
* [UML Class Diagram](https://user-images.githubusercontent.com/76463370/198128779-1584d28b-7429-487f-b6b7-172f194748b4.png)
* [Meeting Minutes](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#meeting-minutes)
  * [Minutes of Meeting 1](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#minutes-of-meeting-1)
  * [Minutes of Meeting 2](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#minutes-of-meeting-2)
  * [Minutes of Meeting 3](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#minutes-of-meeting-3)
  * [Minutes of Meeting 4](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#minutes-of-meeting-4)
* [Key Design Decisions](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-1#key-design-decisions)

---

### Role Table

|         Name         | Roles                                              |
| :------------------: | -------------------------------------------------- |
|       Siger Ma       | Manager, Modeling, Testing, Reviewing, Documenting |
|     Victor Zhao      | Modeling, Testing, Reviewing, Documenting          |
|     Zahra Landou     | Modeling, Testing                                  |
|      Eric Joung      | Modeling, Testing                                  |
| Kieyan Mamiche Afara | Modeling, Testing                                  |
|      Kevin Luo       | Modeling, Testing, Reviewing                       |

### Effort Table

|         Name         | Contributions                                            | Effort (hours) |
| :------------------: | -------------------------------------------------------- | :------------: |
|       Siger Ma       | Requirements, use-case diagram and scenario for FR5, UML class diagram, setup for Gradle, Spring, database and CI workflow, JPA annotations, CRUD repos, persistence testing for Schedule, TimePeriod and ScheduleOfTimePeriod repositories. |       35      |
|     Victor Zhao      | Requirements, use-case diagram/FR8 scenario, UML diagram, setup for database, CRUD repos, JPA annotations, persistence tests for Room and Ticket |       19    |
|     Zahra Landou     | Requirements, use-case diagram and scenario for FR7, UML diagram, CRUD repos, persistence testing for Loan |       18        |
|      Eric Joung      | Requirements, use-case diagram and scenario for FR3, UML diagram, persistence testing for Manager and Employee |       16        |
| Kieyan Mamiche Afara | Requirements, use-case diagram and scenario for FR10, UML diagram, persistence testing for Museum and Visitor |       18        |
|      Kevin Luo       | Requirements, use-case diagram and scenario for FR1, UML diagram, Umple, testing artwork repository, worked on the museum system repository but we decided to remove at the end|       26        |

### Requirements

#### Functional  requirements  
**FR1**. The museum software system shall allow the user to login to their account by entering a unique username and password.  

**FR2**. The museum software system shall generate an employee user account and display its information for the manager to see when he enters the details of a new hire.  

**FR3**. The museum software system shall allow the (museum staff) employee to move artwork from a room/storage.  

**FR4**. The museum software system shall notify the visitor with the pick-up or delivery details when their request to take an item on loan and the payment for it are approved by an employee.  

**FR5**. The museum software system shall allow a visitor to purchase museum passes and add the tickets to their account while also sending them to the visitor via email.  

**FR6**. The museum software system shall allow a visitor to browse all artwork the museum owns and shall generate their availability for loan and rental fees, if it applies, when the user loads the page.  

**FR7**. The museum software system shall allow the (museum staff) employee to update the status of whether the artwork is on loan, on display, or in storage.  

**FR8**. The museum software system shall delete the employee account when the manager fires an employee by using their unique id.  

**FR9**. The museum software system shall allow the manager to decide on the rental fees of artworks that are available for loan.  

**FR10**. The museum software system shall allow the manager to edit employees' schedules and notify the employee of their schedule change.  

#### Non Functional  requirements
**NFR1**. The museum software system be able to display a minimum of 9 artworks without performance deterioration.  

**NFR2**. The museum software system shall be easy to navigate for visitors such that all visitor actions are available within one click from the main page.  

**NFR3**. The museum software system shall load all items on the webpage in less than 10 seconds.  

**NFR4**. The museum software system shall notify a visitor of a loan confirmation within 3 minutes via email.  

**NFR5**. The museum software system shall send a sign up confirmation email to the visitor within 3 minutes. 

### Use-case diagrams

#### Use-case diagram for FR1

**Requirement:** The museum software system shall allow the user to login to their account by entering a unique username and password containing at least 8 characters composed of at least 4 numbers and 2 upper case letters and 2 lower case letters.  

![image](https://user-images.githubusercontent.com/91026604/195999827-923a373b-33fa-4329-89d7-4402d09cb0c3.png)

### Scenario

- Actor: Users of the museum system (visitor, employee, manager)
- Goal: Log a user into the museum system

### Steps for the main scenario

1. The user enters their email and password.
2. The user clicks on the login button.
3. The system validates the user's credentials.
4. The system logs the user into the museum system.

### Alternative scenario

2a. The user enters the wrong credentials  
  2a.1 The system marks the invalid user inputs in red and asks for rectification.  
  2a.2 The user re-enters their credentials.  
  2a.3 Go back to step 3.  
2b. The user forgets their password.  
  2b.1 The user clicks on the forgot password button.  
  2b.2 The user enters their email address they signed in with.  
  2b.3 The system checks if there exists an account with the entered email.  
    2b.3.a Go back to step 1 if there is no account linked to the entered email.  
  2b.4 The system sends an email to the user to reinitialize their password.  
    2b.4.1 The email fails to send.  
    2b.4.2 The system retries sending the email every minute for 10 minutes.  
    2b.4.3 The system alerts the user to contact customer service.  
  2b.5 The user navigates to their email.  
  2b.6 The user clicks on the link sent to their email.  
  2b.7 The user enters their new password.  
  2b.8 Go back to step 1.

## Use-case diagram for FR3

**Requirement:** The museum software system shall allow the (museum staff) employee to move artwork from a room/storage.

### Diagram: 

![image](https://user-images.githubusercontent.com/97411303/197849920-bca011c3-f939-4a63-a1e2-2e9a3e7a74fb.jpg)

### Scenario
 - Actors: Staff of the museum
 - Goal: Move an artwork from one room/storage to another

### Move artwork main success scenario:
1. Staff logs into museum software system 
2. Staff views list of artwork 
3. Staff selects artwork to move 
4. Staff selects room/storage to put artwork in 
5. System validates that the room has remaining capacity 
6. System removes artwork from previous room/storage and adds it to new room/storage 
7. System updates the status of artwork from on display to in storage if artwork moved from room to storage or from in storage to on display if artwork moved from storage to room. 

### Move artwork alternatives:

5a. The room selected to move artwork is at full capacity                                                                                  
    5a1. The system will display a pop-up that says that the room is at full capacity  
    5a2. Go back to step 2

4b. Staff selects artwork from room                                                                                                          
    5b. Staff selects storage room  
    5b1. The system skips step 5 and goes straight to step 6

## Use-case diagram for FR5

**Requirement:** The museum software system shall allow a visitor to purchase museum passes and add the tickets to their account while also sending them to the visitor via email.

### Diagram:

![image](https://user-images.githubusercontent.com/57853339/196300582-4c3fbe53-d531-4f19-9f51-b6ac97f04514.png)

### Scenario
- Actors: Users of the museum (visitor and staff), payment system.
- Goal: Purchase a museum pass and use it.

### Purchase museum pass main success scenario:
1. Visitor logs in to the website.  
2. Visitor visits the page to purchase passes.  
3. Visitor chooses how many passes to purchase and their dates.
4. Visitor enters his payment information.  
5. Visitor confirms payment.  
6. Payment system validates the visitor's payment and generates a receipt.   
7. Museum system validates the purchase and generates a ticket.   
8. Visitor receives his receipt and ticket via email.  
9. Visitor views his tickets from his email or from his account on the website when he is logged in.  
11. Staff verifies the pass validity of visitors at the beginning of their visit to the museum.

### Purchase museum pass alternatives:
1a. Visitor's account session on the website terminates.  
    1a.1. Purchase is cancelled.  
1b. Visitor closes the website.  
    1b.1. Purchase is cancelled.  
2a. Visitor's account session on the website terminates.  
    2a.1. Purchase is cancelled.  
2b. Visitor closes the website.  
    2b.1. Purchase is cancelled.  
3a. Visitor's account session on the website terminates.  
    3a1. The purchase is cancelled.  
3b. Visitor closes the website.  
    3b1. Purchase is cancelled.  
4a. Visitor's account session on the website terminates.  
    4a.1. Purchase is cancelled.  
4b. Visitor closes the website.  
    4b.1. Purchase is cancelled.  
5a. Visitor's account session on the website terminates.  
    5a1. Purchase is cancelled.  
5b. Visitor closes the website.  
    5b.1. Purchase is cancelled.  
5c. Visitor cancels the purchase.  
    5c1. Purchase is cancelled.  
6a. Payment system refuses the visitor's payment.  
    6a.1. Purchase is cancelled and the scenario resumes from step 4 of main scenario.  
8a. Email fails to send.  
    8a.1. Retry sending confirmation email every minute for 10 minutes in background.  
        8a.1a. Warning is issued to the user through his account about possible email errors and advises to contact customer service.  
10a. Visitor visits the museum at the wrong time before the validity period of the pass.  
    10a.a. Visitor buys another pass for the correct time.  
    10a.b. Visitor visits another time.   
10b. Visitor visits the museum at the wrong time after the ticket has expired.  
    10b.1. Visitor buys another pass for the correct time.  

## Use-case diagram for FR7

**Requirement:** The museum software system shall allow the (museum staff) employee to update the status of whether the artwork is on loan, on display or in storage

### Diagram:

![image](https://user-images.githubusercontent.com/97474246/197576585-3886ef1c-e8e9-44ee-8790-eb9a4c25da1b.png)

### Scenario
- Actor: museum staff(manager and employer).
- Goal: Update the status of an artwork.

### Steps for the main scenario

1. Staff logs into the museum software system.
2. Staff performs an action to change the location of an artwork.
3. Staff successfully moves the artwork to another room/storage or accepts the loan request.
4. Depending on the action performed, the museum software system changes the artwork status to "on display", "in storage" or "on loan" on the website.

### Alternative paths

2a. Staff tries to move an artwork from room/storage to loan/storage.
2b. Staff receives a loan request for an artwork.
3a. Staff is unable to move the artwork to another room.  
3a.1 The artwork status remains the same on the website. 
3b. Staff rejects the loan request.
3b.1. The artwork status remains the same on  the website.

## Use-case diagram for FR8

**FR8**. The museum software system shall delete the employee account when the manager fires an employee by using their unique id.  

### Diagram:

<img width="600" alt="image" src="https://user-images.githubusercontent.com/76463370/195948048-97d9b88a-a59f-485a-b85c-42b676fd2293.png">

### FR8 structured scenario
**Steps for main scenario**
1. The manager enters their username and password
2. The manager selects to view the list of all employees
3. The manager clicks on the employee to be fired
4. The manager clicks on "Delete account" to fire the employee
5. The museum software system displays a window with a message that contains the name and id of the employee that prompts the manager to confirm their decision
6. The manager clicks on "Confirm" to delete the account and fire the employee 
7. The employee's account is removed from the museum software system

**Alternative paths**

**1a-1** The manager enters the wrong credentials, use case continues at step 1        
**2a** There are no employees, the use case fails   
**5a-1** The manager realizes they clicked on the wrong employee    
**5a-2** The manager clicks on "Cancel", use case continues at step 3    


## Use-case diagram for FR10

**Requirement:** The museum system shall allow the manager to edit employees' schedules and notify the employee of their schedule change.  

![Use case diagram final picture](https://user-images.githubusercontent.com/77687862/196009374-3a53279b-dff6-42b2-9b29-8a5b373fe042.png)

### Scenario

- Actor: Manager 
- Goal: To edit an employees schedule

### Steps for the main scenario

1. Manager views specific employees schedule. 
2. Manager edits employees schedule. 
3. Employee receives a confirmation email. 
4. System quits out of scheduler menu.

### Alternative scenario

1a. Manager can't find employee's schedule.  
1a.1. Employee's schedule doesn't exist.  
1a.2. Employee's schedule is created and is blank.  
1a.3. Return to step 1.  
2a. Manager cannot edit employees schedule.  
2a.1. Display error that has occurred.  
2a.2. Return to step 2.  
3a. Confirmation email is not received.  
3a.1. Retry sending confirmation email every minute for 10 minutes in background.  
3a.1a. Warning is issued to the user through his account about possible email errors and advises to contact customer service.  
3a.2. Return to step 4.  



# UML Class Diagram

![ECSE 321 - UML](https://user-images.githubusercontent.com/57853339/198415149-d4a5797f-4353-49bb-947c-2a3144d549fb.png)

# Meeting Minutes

## Minutes of Meeting 1
### ECSE 321 – Deliverable 1
**Team 17**  
Monday, October 10, 2022, 1:00 PM - 3:50 PM.  
Online.

|In Attendance:|Regrets:|
|---|---|
|Eric Joung, Kevin Luo, Kieyan Mamiche Afara, Siger Ma, Victor Zhao, Zahra Landou| None     |

### Main purpose of the meeting:
The main purpose of this meeting is to organize ourselves, find and write the requirements.

### Minutes
|Discussion Items:|Actions:|
|---|---|
|1. Find and write requirements.|1. We found and wrote down 10 functional requirements and 5 non functional requirements. During this process, the design of the website, the features, and the database structure were also briefly discussed.|
|2. Schedule meetings and work schedules. Figure out work distribution|2. We distributed the 6 most important requirements to each member so they can each work on one use-case diagram. The next meeting was also scheduled.|

###  Goal for next meeting
1. Design the domain model.
2. Setup GitHub project, wiki, README file.

### Roles & Responsibilities in the meantime
**Everyone:** Draw up the use-case diagrams and write a scenario for the requirement assigned to them.

### Next date of meeting
The next meeting will begin on **Friday, October 10, 2022, 6:00 pm** at **Trottier**.

## Minutes of Meeting 2
### ECSE 321 – Deliverable 1
**Team 17**  
Friday, October 14, 2022, 6:00 PM - : 9:00 PM.  
Trottier Building.

|In Attendance:|Regrets:|
|---|---|
|Eric Joung, Kevin Luo, Kieyan Mamiche Afara, Siger Ma, Victor Zhao, Zahra Landou| None     |

### Main purpose of the meeting:
The main purpose of this meeting is to design the UML class diagram.

### Minutes
|Discussion Items:|Actions:|
|---|--------|
|1. Design UML class diagram.| 1. We mostly finished designing the class diagram with a few questions left that we need to clarify. Questions: 1) When to use unidirectional or bidirectional associations 2) Inheritance of the ids 3) Unsure about the implementation of the abstract Staff class (maybe better to make Manager subclass of Employee)|

###  Goal for next meeting
1. Review the use-case diagrams and scenarios.
2. Review the Gradle and Spring setup.
3. Start writing the Umple file.

### Roles & Responsibilities in the meantime
**Everyone:** None.

### Next date of meeting
The next meeting will begin on **Saturday, October 14, 2022, 4:00 PM**, **online**.

## Minutes of Meeting 3
### ECSE 321 – Deliverable 1
**Team 17**  
Saturday, October 15, 2022, 4:00 PM  - 6:00 PM.  
Online.

|In Attendance:|Regrets:|
|---|---|
|Eric Joung, Kevin Luo, Kieyan Mamiche Afara, Siger Ma, Victor Zhao, Zahra Landou| None     |

### Main purpose of the meeting:
The main purpose of this meeting is to review tasks that are completed.

### Minutes
|Discussion Items:|Actions:|
|---|--------|
|1. Review the use-case diagrams and scenarios.| 1. Review is done and most use-case diagrams are done.|
|2. Review the Gradle and Spring setup.|2. Reviewed and informed everyone on how to build and run the back-end application.|

###  Goal for next meeting
1. Start writing the Umple file.

### Roles & Responsibilities in the meantime
**Everyone:** Create the issues for the requirements. Setup the local computers to run the Gradle application.

### Next date of meeting
The next meeting will begin on **Saturday, October 22, 2022, 3:00 PM** at **Trottier building**.

## Minutes of Meeting 4
### ECSE 321 – Deliverable 1
**Team 17**  
Saturday, October 22, 2022, 3:00 PM  - 6:00 PM.  
Trottier Building.

|In Attendance:|Regrets:|
|---|---|
|Eric Joung, Kevin Luo, Kieyan Mamiche Afara, Siger Ma, Victor Zhao, Zahra Landou| None     |

### Main purpose of the meeting:
The main purpose of this meeting is to review our domain model and generate its code.

### Minutes
|Discussion Items:|Actions:|
|---|--------|
|1. Go over each members’ progress on PostgreSQL database initializations.| 1. Help was provided, and everyone completed the initial setup for the application.|
|2. Modify the domain model.|2. After consulting with Professor Marwan Kanaan and with TA Louis Hildebrand, we realized some changes to our UML class diagram were necessary. We need to better implement dates for good software engineering practice and to modify how tickets are implemented so they are not unlimited by time. We also needed to review some association multiplicities and directions. This was done and completed. Finished designing UML diagram.|
|3. Generate Java code from finalized Umple class diagram.|3. Generated Java model from Umple Code in branch ‘issue32’.|
|4. Worked on continuous integration.|4. Continuous integration workflow was implemented, but some errors and issues persist. A question was asked for this on the Discussion Boards on myCourses and we are waiting for an answer.|

### Tasks Left
* JPA annotations
* CRUD repositories
* Finalize persistence layer
* Test persistence layer

### Next date of meeting
No next meeting. The rest of the tasks can be completed individually after dividing them.

# Key Design Decisions

The employees will not be able to create their own accounts upon getting hired, the manager will create the account for them. The employees will then receive an employee id and password that they can use to login to the museum system, much like everyone else. Their id will be unique and they can always change their password. (Update Oct 13: In class the professor confirmed this, but we had made this decision before the announcement)

Oct 14:
We’ve defined a shift class that has a name attribute, where we can define default shifts (For employees: morning, afternoon, night, fullDay and for the museum: regularHours, holidayHours, closed) along with their starting and ending hours. We will prepopulate the Shift table in the database upon launching the application for the first time. We will also prepopulate the database with a few default artworks. 
Starting and ending hours of the museum are represented by integers instead of Date.
Capacity of rooms will be checked with a counter.

Oct 22:
We’ve created a Ticket class with a date attribute so that visitors are able to buy a one-pass ticket for a particular date of their choosing.
We removed the Shift class and added startDate and endDate attributes in the TimePeriod class so as to allow the museum software system to check if a ticket purchase is valid by checking for if the museum is closed. Also since using integers and military time notation is bad practice, we decided it would be best to use Date objects.


