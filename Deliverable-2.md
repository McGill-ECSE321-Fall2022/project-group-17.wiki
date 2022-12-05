# Table of Contents

* [To Run the Application](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-2#to-run-the-application)
* [Role Table](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-2#role-table)
* [Effort Table](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-2#effort-table)
* [Meeting Minutes](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-2#meeting-minutes)
* [Key Design Decisions](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Deliverable-2#key-design-decisions)
* [RESTful service endpoints documentation](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/RESTful-service-endpoints-documentation)
* [Software Quality Assurance Plan and Report](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Software-Quality-Assurance-Plan-and-Report)

---
# To Run the Application
Refer to [Setup.md](https://github.com/McGill-ECSE321-Fall2022/project-group-17/blob/main/Setup.md)


# Role Table

|         Name         | Roles                                              |
| :------------------: | -------------------------------------------------- |
|       Siger Ma       |     Manager, Reviewer, Testing, Merging     |
|     Victor Zhao      |     Manager, Testing, Documenting      |
|     Zahra Landou     |     Testing     |
|      Eric Joung      |     Testing     |
| Kieyan Mamiche Afara |     Testing, Documenting     |
|      Kevin Luo       |     Testing, Documenting    |

# Effort Table

|         Name         | Contributions                                            | Effort (hours) |
| :------------------: | -------------------------------------------------------- | :------------: |
|       Siger Ma       | Responsible for pull requests, Room, parts of Artwork, parts of Employee. Wrote service classes, controller classes, unit tests and integration tests. Integration of software. |      49       |
|     Victor Zhao      | Responsible for Museum, Employee and Scheduling. Wrote service classes, controller classes, unit tests and integration tests. Documented. |      55       |
|     Zahra Landou     | Responsible for parts Artwork and Ticket. Wrote service classes, controller classes, unit tests and integration tests. |      47       |
|      Eric Joung      | Responsible for Loan. Wrote service classes, controller classes, units tests and integration tests. |     34        |
| Kieyan Mamiche Afara | Responsible for parts of Artwork and Room. Wrote service classes, controller classes, unit tests and integration tests. Documented. |      36       |
|      Kevin Luo       | Responsible for Authentication and Registration. Wrote service classes, controller classes, unit tests and integration tests. Documented. |     41      |


# Meeting Minutes

### Minutes 1
**Date** : November 6, 2022  
**Time** : 1:50 PM - 4:00 PM  
**Location** : Trottier, in person  
**Attendees** : Eric Joung, Zahra Landou, Kieyan Mamiche Afara, Victor Zhao, Siger Ma, Kevin Luo  
**Purpose of Meeting**: The main purpose of this meeting is to first figure out what to do, then define and assign tasks for all members for Deliverable 2.  

#### Discussion Items
Better understand what needs to be done for this deliverable.  
To do so, we read past year’s tutorials notes (this year’s notes are not yet available) to better understand what must be implemented on a high-level for this Deliverable.

Define tasks and assign them.  
Siger went through the project description, our requirements and our use-case diagrams to determine what the features we need to implement are. He then created issues or updated them on the Kanban board. After defining the tasks, we separated them and assigned issues to team members.

#### To-do
Look into the CrudRepository interface.
Look into how to write Springboot tests.
Implement the tasks assigned to them


# Key Design Decisions

We decided to add an additional boolean to the Artwork class to indicate if an artwork is on loan or not.

In our service folder, we created a DtoUtility.java file that contains all the helper methods to convert an object to a Dto.

We decided to make the startDate and endDate of the TimePeriodDto class into Strings instead of Timeperiods, because it makes it easier to manipulate and parse in our integration tests.

We decided we would attempt to write a testing suite for integration tests using the TestRestTemplate since it is more complete than just using Postman or curl.

# RESTful service endpoints documentation

See report [here](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/RESTful-service-endpoints-documentation).

# Software Quality Assurance Plan and Report

See report [here](https://github.com/McGill-ECSE321-Fall2022/project-group-17/wiki/Software-Quality-Assurance-Plan-and-Report).



