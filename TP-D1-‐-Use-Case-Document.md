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

### 2. Functions of System

#### **2.1 Search for Events**
- **Use case name**: Event Search Functionality
- **Scope**: Secure Ticketing System
- **Level**: User Goal
- **Primary Actor**: User
- **Stakeholders and Interests**:
  - **User**: Wants an efficient and user-friendly method to search for events.
  - **Event Organizer**: Interested in maximizing the visibility and attendance of the events.
- **Preconditions**: None. (User doesn't need to be logged in to search for events.)
- **Success Guarantee**: User successfully finds and views details of desired events.
- **Main Success Scenario**:
  1. User navigates to the event search section.
  2. User enters specific search criteria to find events, into a search bar.
  3. User selects filters to assist in narrowing down search results.
  4. User sorts results based on preferred factors such as date and price.
  5. System displays a list of events matching the criteria.
  6. User views detailed information of selected events.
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

#### **2.3 Mock Process Payment**
- **Use case name**: Mock Process Payment
- **Scope**: Secure Ticketing System
- **Level**: User Goal
- **Primary Actor**: User
- **Stakeholders and Interests**:
  - **User**: Expects a smooth and secure payment process.
  - **System Administrator**: Ensures the system simulates a secure and smooth payment process without real transaction taking place.
- **Preconditions**: The user has selected tickets for purchase and is in the payment section.
- **Success Guarantee**: User successfully completes the mock payment process.
- **Main Success Scenario**:
  1. User enters payment details in the provided fields.
  2. System validates the entered payment details.
  3. System processes the mock payment successfully.
- **Extensions**:
  3a. System shows an error message if the mock payment process fails.
- **Special Requirements**: Integration with a mock payment gateway to simulate the payment process.
- **Technology and Data Variations List**: N/A
- **Frequency of Occurrence**: High
- **Miscellaneous**: The mock payment gateway should resemble a real payment gateway to give users a realistic experience.

#### **2.4 Display Message of Payment Success**
- **Use case name**: Display Message of Payment Success
- **Scope**: Secure Ticketing System
- **Level**: User Goal
- **Primary Actor**: System
- **Stakeholders and Interests**:
  - **User**: Expects a clear confirmation that the payment was successful.
  - **System Administrator**: Needs to ensure the system accurately communicates the status of the payment to the user.
- **Preconditions**: The mock payment process has been successfully completed.
- **Success Guarantee**: User sees a clear confirmation message indicating successful payment.
- **Main Success Scenario**:
  1. System verifies the success of the mock payment process.
  2. System displays a success message to the user.
- **Extensions**: N/A
- **Special Requirements**: Clear and user-friendly interface to convey success messages.
- **Technology and Data Variations List**: N/A
- **Frequency of Occurrence**: High
- **Miscellaneous**: The message should be concise and clearly indicate the success of the transaction.

#### **2.5 Update Ticket Inventory**
- **Use case name**: Update Ticket Inventory
- **Scope**: Secure Ticketing System
- **Level**: System Operation
- **Primary Actor**: System
- **Stakeholders and Interests**:
  - **Event Organizer**: Requires an accurate and real-time update of the ticket inventory.
  - **System Administrator**: Needs to maintain accurate data on ticket inventory for management and reporting.
- **Preconditions**: Tickets have been successfully purchased through the system.
- **Success Guarantee**: The ticket inventory is updated accurately to reflect the new status.
- **Main Success Scenario**:
  1. System acknowledges the successful transaction.
  2. System updates the ticket inventory to reflect the purchase.
  3. System maintains an accurate count of available tickets for the event.
- **Extensions**:
  - 3a. System sends a notification to the event organizer if the ticket inventory reaches a low threshold.
- **Special Requirements**: Integration with a robust database system to maintain and update ticket inventory in real-time.
- **Technology and Data Variations List**: N/A
- **Frequency of Occurrence**: Moderate
- **Miscellaneous**: The system should be able to handle high traffic and multiple concurrent updates to the ticket inventory without errors or delays.

#### **2.6 Receive Confirmation and Tickets**
- **Use case name**: Receive Confirmation and Tickets
- **Scope**: Secure Ticketing System
- **Level**: User Goal
- **Primary Actor**: System
- **Stakeholders and Interests**:
  - **User**: Expects to receive a confirmation email/text after a successful ticket purchase.
- **Preconditions**: The user has successfully purchased a ticket.
- **Success Guarantee**: User receives a confirmation email/text with ticket and event details.
- **Main Success Scenario**:
  1. System triggers a confirmation message after successful payment.
  2. User receives an email/text with the ticket, event details, and a confirmation number.
- **Extensions**: N/A
- **Special Requirements**: Integration with email and SMS gateways.
- **Technology and Data Variations List**: N/A
- **Frequency of Occurrence**: Moderate


### 3. Stretch Goals

#### 3.1 Google Calendar Integration
(Follow the same template with respective details for Google Calendar Integration)

#### 3.2 Seat Selection
(Follow the same template with respective details for Seat Selection)

## Conclusion
This document outlines the primary use cases for the Secure Ticketing System to be developed for the College of Charleston. Each use case provides a structured overview of the different functionalities that will be implemented, fulfilling the stakeholder interests and requirements.
