# Secure Ticketing System Use Case Document

## Purpose
The College of Charleston requests the development of a secure application to facilitate the selling of event tickets, allowing users to search and purchase tickets to various events.

## Use Case Specification

### 1. User Authentication

#### **1.1 Secure Login**
- **Use case name**: Secure Login
- **Scope**: Secure Ticketing System
- **Level**: User Goal
- **Primary Actor**: User
- **Stakeholders and Interests**:
  - **User**: Wants a secure and reliable method to login to the system.
  - **System Administrator**: Requires the system to maintain security and reliability.
- **Preconditions**: The user is registered and has valid login credentials.
- **Success Guarantee**: User is successfully logged in to the system.
- **Main Success Scenario**:
  1. User navigates to the login page.
  2. User enters their unique username and password.
  3. System validates the credentials and grants access to the user.
- **Extensions**:
  - 3a. System displays an error message for incorrect credentials.
- **Special Requirements**: None.
- **Technology and Data Variations List**: 
  - Utilization of secure and encrypted channels for data transmission.
- **Frequency of Occurrence**: Very High
- **Miscellaneous**: None

#### **1.2 Unique Username**
- **Use case name**: Unique Username Registration
- **Scope**: Secure Ticketing System
- **Level**: User Goal
- **Primary Actor**: User
- **Stakeholders and Interests**:
  - **User**: Wants to secure a unique identifier within the system.
  - **System Administrator**: Needs to maintain a database of unique identifiers for security and data integrity.
- **Preconditions**: The user is on the registration page, ready to create a new account.
- **Success Guarantee**: User successfully registers with a unique username.
- **Main Success Scenario**:
  1. User inputs a desired username during the registration process.
  2. System verifies the uniqueness of the username in the database.
  3. User successfully registers with a unique username.
- **Extensions**:
  - 2a. The system prompts the user to choose another username if the chosen one is already taken.
- **Special Requirements**: None.
- **Technology and Data Variations List**:
  - Utilization of a robust database system to store and verify usernames.
- **Frequency of Occurrence**: High.
- **Miscellaneous**: Ensuring the privacy and security of user data is a top priority.

#### **1.3 Secure Password**
- **Use case name**: Secure Password Creation
- **Scope**: Secure Ticketing System
- **Level**: User Goal
- **Primary Actor**: User
- **Stakeholders and Interests**:
  - **User**: Wants to create a secure password that protects their account and personal information.
  - **System Administrator**: Requires users to create strong passwords to ensure system security and data protection.
- **Preconditions**: The user is on the registration page, creating a new account.
- **Success Guarantee**: User sets up a secure password adhering to the set criteria.
- **Main Success Scenario**:
  1. User begins to create a password during the registration process.
  2. User creates a password adhering to the criteria: a minimum of 15 characters, including lowercase and uppercase letters, numbers, and special characters.
  3. System verifies the strength and criteria of the password.
  4. User successfully creates a secure password.
- **Extensions**:
  - 2a. System prompts the user to create a password fulfilling the criteria if the entered password does not meet the requirements.
- **Special Requirements**: None.
- **Technology and Data Variations List**:
  - Implementation of encryption algorithms to store passwords securely.
- **Frequency of Occurrence**: High.
- **Miscellaneous**: Ensuring strong encryption and hashing algorithms are in place for password security.

#### **2.1 Search for Events**
- **Use case name**: Event Search Functionality
- **Scope**: Secure Ticketing System
- **Level**: User Goal
- **Primary Actor**: User
- **Stakeholders and Interests**:
  - **User**: Wants an efficient and user-friendly method to search for events.
  - **Event Organizer**: Interested in maximizing the visibility and attendance of the events.
- **Preconditions**: The user is logged into the system.
- **Success Guarantee**: User successfully finds and views details of desired events.
- **Main Success Scenario**:
  1. User navigates to the event search section.
  2. User enters specific search criteria to find events.
  3. System displays a list of events matching the criteria.
  4. User views detailed information of selected events.
- **Extensions**:
  - 3a. System displays a message if no events match the search criteria.
- **Special Requirements**: None.
- **Technology and Data Variations List**:
  - Integration with a dynamic database to update and display event information in real-time.
- **Frequency of Occurrence**: High.
- **Miscellaneous**: Ensuring the accuracy and up-to-dateness of event information is critical.

#### **2.2 Purchase Tickets**
- **Use case name**: Ticket Purchase Process
- **Scope**: Secure Ticketing System
- **Level**: User Goal
- **Primary Actor**: User
- **Stakeholders and Interests**:
  - **User**: Aims to purchase tickets for events conveniently and securely.
  - **Event Organizer**: Interested in selling tickets efficiently and monitoring ticket sales dynamically.
  - **System Administrator**: Ensures smooth and secure transactions, maintaining the integrity of ticket sales data.
- **Preconditions**: The user has found an event they are interested in and are logged into the system.
- **Success Guarantee**: User successfully purchases tickets and receives a confirmation message.
- **Main Success Scenario**:
  1. User selects the desired event.
  2. User chooses the number of tickets to purchase.
  3. User proceeds to the payment section.
  4. User completes the mock payment process.
  5. System verifies the payment and displays a success message.
  6. System updates the ticket inventory accordingly.
- **Extensions**:
  - 4a. System displays an error message if there is an issue during the payment process.
  - 6a. System notifies the user if the tickets are sold out during the process.
- **Special Requirements**: Integration with a reliable mock payment gateway.
- **Technology and Data Variations List**:
  - Integration with a dynamic database to update and monitor ticket inventory in real-time.
- **Frequency of Occurrence**: Moderate.
- **Miscellaneous**: Maintaining a reliable and secure payment process is crucial, along with real-time updates to ticket inventory.



## Stretch Goals

### 3.1 Google Calendar Integration
(Follow the same template with respective details for Google Calendar Integration)

### 3.2 Seat Selection
(Follow the same template with respective details for Seat Selection)

## Conclusion
This document outlines the primary use cases for the Secure Ticketing System to be developed for the College of Charleston. Each use case provides a structured overview of the different functionalities that will be implemented, fulfilling the stakeholder interests and requirements.
