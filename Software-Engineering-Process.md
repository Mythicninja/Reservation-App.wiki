## System Design and Architectural Pattern
* System Design: Interactive - The system primarily functions by reacting to User input in order to complete its goals.
* Architectural Pattern: Model-View-Controller(MVC) - The system works by utilizing a controller in order to create a separation between the GUI and business objects, and reduce coupling.

## List of Non-Functional Requirements:
* NFR1: The system should have the capability of hosting multiple users making reservations at the same time.
* NFR2: The system should allow companies to post their services for reservations and allow users to easily reserve the times that companies post.
* NFR3: The system should show a list of all the available reservations that a customer can reserve in a manner that is easy to use and efficient.
* NFR4: The system should allow varying staff members of the company to easily update reservation information and make necessary changes.
* NFR5: The system should give the user the ability to make reservation changes depending on their needs or cancel if necessary.

## List of Functional Requirements (Priority Weight):
* FR1: The system must allow the user to reserve an available spot for a service at a specified date. (10)
* FR2: The system must allow the staff of a company to modify service information. (3)
* FR3: The system must allow a customer to modify their reserved spots. (8)
* FR4: The system must allow the user to create an account. (2)
* FR5: The system must allow the user to view a list of services that have available reservations.  (4)
* FR6: The system must allow a company to create a service. (9)
* FR7: The system must allow a customer to search and filter for specific types of services. (6)
* FR8: The system must update the list of available reservations when a user reserves a spot. (5)
* FR9: The system must allow a customer to cancel a reservation. (7)
* FR10: The system must allow the user to have the option to create another reservation after the completion of one. (1)

## List of Constraints:
* Constraint 1: Lack of expertise in Git.
* Constraint 2: Very little time for implementation.
* Constraint 3: Zero Budget.
* Constraint 4: Cannot use a real Database or UI.

<img width="639" alt="Screen Shot 2023-04-02 at 10 53 34 PM" src="https://user-images.githubusercontent.com/65622524/229407830-2c53160f-2a69-4277-90e0-1a18d4fce65b.png">

## Noun/Verb Phrases:
* customer reserves service(s)
* company modifies reservation information
* customer views list of services
* company modifies service information
* customer searches through the list of services

## Domain Model Diagram:
<img width="803" alt="Screen Shot 2023-05-02 at 1 22 02 PM" src="https://user-images.githubusercontent.com/65622524/235766267-1a77e778-e9c4-4312-8513-62335e4c7d07.png">


## Abstract/High-level Usecases
Abstract use-case with unique id: UC1: makeReservation
TUCBW: User clicking a service from the list of available services.
TUCEW: Service’s available reservation times are updated.

Abstract use-case with unique id: UC2: editService
TUCBW: A staff member clicks edit on an existing service.
TUCEW: The user receives a message saying the change has been successfully saved.

Abstract use-case with unique id: UC3: editReservation
TUCBW: Customer clicking edit reservation.
TUCEW: Customer confirming changes.

Abstract use-case with unique id: UC4: createAccount
TUCBW: User clicking sign up button.
TUCEW: User logging into a new account.

Abstract use-case with unique id: UC5: findService
TUCBW: User clicks search bar.
TUCEW: User successfully finding the service they need.

## Expanded Usecases
<img width="651" alt="Screen Shot 2023-04-02 at 11 03 56 PM" src="https://user-images.githubusercontent.com/65622524/229408994-5f4976cf-6f3d-4c47-81b2-816a26982c3d.png">
<img width="636" alt="UC2" src="https://user-images.githubusercontent.com/65622524/235406350-832f7259-8f6a-4b8f-8379-459170a4180d.png">
<img width="636" alt="UC3" src="https://user-images.githubusercontent.com/65622524/235406357-9561b73e-57f7-41a2-a6ea-4a98d190552e.png">
<img width="643" alt="Screen Shot 2023-04-02 at 11 04 44 PM" src="https://user-images.githubusercontent.com/65622524/229409020-0b9cad8c-cbed-4bb9-a206-bde01c98df8d.png">
<img width="647" alt="Screen Shot 2023-04-02 at 11 04 57 PM" src="https://user-images.githubusercontent.com/65622524/229409018-6fba827e-d3cd-4716-b898-bca3917dc653.png">

## FR & UC Traceability Matrix
<img width="633" alt="Screen Shot 2023-04-02 at 11 05 20 PM" src="https://user-images.githubusercontent.com/65622524/229409016-b24c4836-aced-4f77-8d82-fd8d988b25d6.png">

## Usecase Diagram
<img width="481" alt="Screen Shot 2023-04-02 at 11 06 43 PM" src="https://user-images.githubusercontent.com/65622524/229409115-1b258bd6-0ffe-456a-b84e-d54327b94ce6.png">

## Sequence Diagrams
### Non-Trivial Steps:
* 1.Saves updated reservation information
* 2.Saves updated service information
* 3.Saves information
* 4. Creates account
* 5.Shows a list of best-matching terms
### SQD1:
![SQD 1](https://user-images.githubusercontent.com/65622524/236362621-be889549-5daa-4f36-b237-f79e0da04e1c.png)
### SQD2:
![SQD 2](https://user-images.githubusercontent.com/65622524/236362630-71b7772a-ff91-4ebb-88eb-01a925a2233b.png)
### SQD3:
![SQD 3](https://user-images.githubusercontent.com/65622524/236362645-ac8558ca-f9b3-4baf-9ec6-de7da26742fa.png)
### SQD4:
![SQD 4](https://user-images.githubusercontent.com/65622524/236362653-7b1c0d58-70ac-4c30-8db2-2e12325eb7c3.png)
### SQD5:
![SQD 5](https://user-images.githubusercontent.com/65622524/236362667-bf089f86-eaad-4505-aaca-315724f54407.png)

## Design Class Diagram
<img width="492" alt="DCD" src="https://user-images.githubusercontent.com/65622524/235766081-5382bcd1-d7b7-4109-9f90-37c1c49ebb9d.png">


### Grasp Concepts Used:
* Controller: Controller/DBMngr Objects
* Indirection: Through the use of controller objects
* Info Expert: User holds its own information
* Creator: DBMngr creates the user
* Low Coupling/High Cohesion: Achieved through other grasp patterns and low dependencies

## Testing Design
For this particular project, the team decided to move forward with black box testing since we wanted to mainly ensure that all of the classes would be able to function properly. One of the advantages is that we can observe if services and especially reservations are being instantiated correctly and being listed in the database. Had we had more time to work on the project, the implementation of white box testing as well as black box/white box fuzzing would have been pursued. These designs would have helped ensure user input validation as well as determining if any weird input pattens (i.e. adding random characters such as "%" in strings or using large/negative numbers and chars as parameters for the date and slot 2D array creations) would cause the system to malfunction in some way.

Some of the main scenarios the team focused on is with the reservation creation and whether: a) the reservation object includes all of the needed information and is successfully translated into the database and b) whether the database is able to successfully get a reservation. With more time, the team would have also tested a) what happens when a service wants to add a certain amount of slots and certain amount of dates b) what would happen if a user searches for a service that isn't available or hasn't been created c) what happens if a user only wants to a certain field in their reservation d) would the database update correctly when removing reservations, users, and services.

For the JUnit testing implementation, the team focused primarily on the creation of a reservation for the sake of time and wanted to ensure that the test cases would cover all of the code required for creating a reservation since this is the systems main requirement. This included testing whether a service exists to create a reservation, the information was added correctly (and testing whether every field is correct in the reservation object), as well as if the database updated correctly (through the use of the DBtest cases).