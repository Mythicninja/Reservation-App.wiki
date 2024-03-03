# Reservation Application Overview

## System Design and Architectural Pattern

### System Design: Interactive
The reservation application primarily functions by enabling users to create and manage reservations through client-side interactions.

### Architectural Pattern: Model-View-Controller (MVC)
Utilizing the Model-View-Controller pattern, the application separates the user interface (View) from the business logic (Model) and user input handling (Controller), promoting modularity and maintainability.

## Functionality

- **Reservation Creation**: Users can create reservations through the client-side interface.
- **Reservation Management**: Users can view, modify, and cancel reservations through the user-side interface.
- **Company Operations**: Staff members can modify service and reservation information through backend processes.
- **User Authentication**: Users can create accounts to access reservation features.

## Non-Functional Requirements
1. Hosting: Capable of handling multiple users making reservations simultaneously.
2. Services: Allow companies to post services for reservations and enable users to reserve available times.
3. Reservation Display: Show a list of available reservations in an easy-to-use manner.
4. Staff Access: Enable staff members to easily update reservation information.
5. Flexibility: Provide users with options to modify or cancel reservations.

## Constraints
1. Limited Git Expertise.
2. Time Constraints for Implementation.
3. Budgetary Limitations.
4. Absence of Real Database or UI.

## User Interactions
- **User**: Creates, views, modifies, and cancels reservations.
- **Staff**: Updates service and reservation information.
- **System**: Facilitates reservation creation, management, and data handling.

## Engineering Process
- **Client-Side Reservation Creation**: Through user interactions, reservations are created.
- **Backend Operations**: Staff members manage service and reservation information.
- **Engineering Iterations**: Refinement of features and processes to meet requirements.
- **Testing**: Black box testing ensures proper functionality without direct access to the front end.
