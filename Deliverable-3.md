# Table of Contents

* [To Run the Application](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-3#to-run-the-application)
* [Role Table](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-3#role-table)
* [Effort Table](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-3#effort-table)
* [Meeting minutes](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-3#meeting-minutes)
* [Key Design Decisions](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-3#key-design-decisions)
* [Architecture Model](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-3#architecture-model)
* [Frontend Description](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-3#frontend-description)
* [Website Demo](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/website-demo)

---
# To Run the Application

Refer to [Setup.md](https://github.com/McGill-ECSE321-Fall2022/project-group-17/blob/main/Setup.md)


# Role Table

|         Name         | Roles    |
| :------------------: | -------- |
|       Siger Ma       |     Manager, Reviewer, Documenting, Developer  |
|     Victor Zhao      |    Developer, Documenting   |
|     Zahra Landou     |     Documenting     |
|      Eric Joung      |       Developer, Documenting   |
| Kieyan Mamiche Afara |       Developer, Documenting   |
|      Kevin Luo       |    Manager, Reviewer, Developer      |

# Effort Table

|         Name         | Contributions                                                                               | Effort (hours) |
| :------------------: | ------------------------------------------------------------------------------------------- | :------------: |
|       Siger Ma       | Designed UI pages organization. Creating issues and managing Kanban board. Responsible for multiple UI components (see project board), backend improvements for artwork, room, loan and ticket RESTful APIs. Integration of software and SQL dump. |        47       |
|     Victor Zhao      | Learn React and JS, responsible for manager viewing all employees and viewing/editing the employee's schedule, employee viewing their own schedule, documented                                                                                            |        24        |
|     Zahra Landou     |  Documented                                                                                           |    5            |
|      Eric Joung      |  Learn React and JS, did most of the UI for loan page and some of manager home page, documented                                                                                          |           21     |
| Kieyan Mamiche Afara | Learn React and JS, did most of the UI for edit room, edit artwork loan info, edit artwork info and move artwork, documented the system architecture                                                                                             |      23          |
|      Kevin Luo       | Frontend setup. Account authorization management and restricting RESTful endpoints. Responsible for login, editing Profile (manager, visitor, employee), sign up page for visitors, creating employee accounts from manager account, navigation bar, visitor home page, employee home page. Helping in debugging.                      |      43          


# Meeting Minutes

### Minutes 1
**Date** : November 28, 2022  
**Time** : 1800 - 2130  
**Location** : Trottier, in person  
**Attendees** : Eric Joung, Zahra Landou, Kieyan Mamiche Afara, Victor Zhao, Siger Ma, Kevin Luo  
**Purpose of Meeting**: The main purpose of this meeting get everyone up to date on the tools we'll be using and how to use them, then assign tasks for all members for Deliverable 3.  

#### Discussion Items
Show people who aren't familiar with React how to get started, walk through code that's already been written by more experienced members and point out important concepts and tools used. Since we are not using Vue.js, the tutorial notes and the TAs are less helpful, so we have to read through documentation and watch tutorials to get familiar with React. Luckily we have members on our team who have experience with React already. 

Define tasks and assign them.  
Siger went through the project description, our requirements and our use-case diagrams to determine what the features we need to implement are. He then created issues or updated them on the Kanban board. After defining the tasks, each member picked what tasked they wanted to work on.

Talked about the presentation, who will speak, what we'll demo and how we'll dress.
Victor Siger and Eric will speak. The demo will be ready for November 30, just have to merge a few prs. Dress business casual.

#### To-do
* For those who aren't familiar with React, read through React documentation. A good one is the [official react website](https://reactjs.org/). Also, can use MDN as a helpful guide for javascript.
* Continue working on issues
* Merge necessary prs for demo


# Key Design Decisions

We decided that we would use Material UI's APIs for some of our features since we like the clean look and customizability they offer. We chose not to use a template because we wanted to get more hands on experience with just using HTML/CSS/javascript to format things the way we wanted. Most of us don't have much front-end experience so we figured that not using a premade template would be an excellent way to increase our skills.

![Museum UI](https://user-images.githubusercontent.com/97474246/205728881-902e919d-3797-4d2e-85bf-b14aad34e0dc.png)

# Architecture Model

<img width="947" alt="Screenshot 2022-12-05 at 6 15 15 PM" src="https://user-images.githubusercontent.com/77687862/205763748-0f0c6822-cf9a-44e0-b4f0-0d2e241fdf6c.png">

# Frontend Description

## Not Logged-In User

### Home Page

The home page for not logged-in users is the same as the visitor's home page. They are able to view the artworks of different rooms and view the museum's information, such as its name, the visit fee and the museum's opening hours. However, from here attempting to buy a ticket or loan an artwork leads the user to the log in page.

## Visitor Page

### Home Page

The home page for visitor's gives quick access to the different rooms of the museum through a carousel of room cards, allowing the users to get a sneak peak of the room's general ambiance through the card's pictures. Under that, the visitor can quickly access their tickets, buy new tickets, loan requests they've made and the museum info page with buttons.

### View Loans

The loan page display's the visitor's loan requests as well as their status. The visitors delete their loan requests only if the loan request isn't active, meaning it's a loan request that got accepted by an employee.

### View Tickets

The ticket page display's the visitor's active tickets as well as expired ones. It also allows visitors to buy more tickets through the use of an intuitive button that opens a modal form to buy tickets. They can choose the number of tickets they wish to purchase and their date. The total price is also displayed in the form.

### View museum info 
The user can view the museum's information, such as its name, the visit fee and the museum's opening hours.

## Employee Page

### View Schedule 
Through scrolling down on the the employee home page, the employee can see the their own schedule by clicking on the "View your schedule" button. They see their individual shifts upon clicking the button.

### View museum info
The user can view the museum's information, such as its name, the visit fee and the museum's opening hours.

### Manage Loans

By selecting Loan on the navigation bar at the top of the screen, the employee can view all the loan requests as well as accept them. The employee can also view all the artworks which are on loan, and take them off loan. This page is the key page in order for either the manager or an employee to manage everything to do with loans.

### Manage Tickets

By selecting Ticket on the navigation bar at the top of the screen, the employee can view all the tickets of a visitor based on the visitor’s id. In this view, the employee can see all the tickets of the visitor as well as whether the ticket is valid, and how long the ticket is valid for.  The employee can also see the id of the ticket as well.

### Manage Rooms and Artwork

By selecting Room on the navigation bar at the top of the screen, the employee can view all the rooms by their name. Once the employee clicks on a specific room, they can view the room and all the artwork in it. The employee can edit the artwork's information as well as move the artwork to a different room. The employee can also create a new room or edit the current room. 


## Manager Home Page

The manager can do anything an employee can, so we'll focus on describing the manager's perks.

### Manage Employees

By scrolling down the Manager Home page page, the manager sees the manage employees button. Once the manager clicks on it, they are brought to a page that lists all their current employees. Each employee's name, email address and schedule can be viewed. On this page, the manager can hire or fire an employee. Also, should the manager view a particular employee's schedule, they are brought to the employee's schedule page, where the manager is able to see and edit the employee's shifts by adding or removing as they please.

### Edit Museum Info

Through scrolling down the Manager Home page, the manager can see the museum info button, and if they click it, they can view and edit the museum info (name, visit fee). The manager is also able to view and edit the museum's schedule. 


# Website Demo
 The website frontend GUI can be found [here](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/website-demo)