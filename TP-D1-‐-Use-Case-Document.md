# Secure Ticketing System Use Case Document

## Purpose

The College of Charleston requests the development of an application to facilitate the sale of event tickets. This system should enable users to search for events and purchase tickets seamlessly.

## Overview

The project aims to implement a secure ticketing system using a Java application for the College of Charleston events, which interacts efficiently with a database.

## Technical Requirements

- The system must be developed using the Java object-oriented programming language.
- Include unit tests for each applicable method to ensure robustness and reliability.

## Must Have's (MVP)

### 1. User Authentication

#### 1.1 Secure Login
- **Primary Actor**: User
- **Preconditions**: The user has successfully registered.
- **Main Flow**:
  1. The user opens the login page.
  2. The user enters their unique username and password.
  3. The system validates the credentials and logs in the user.
  4. The user accesses the available features.
- **Alternate Flow**:
  1. The system displays an error message if the credentials are incorrect.
- **Postconditions**: The user gains access to their account.

#### 1.2 Unique Username
- **Primary Actor**: User
- **Preconditions**: The user is on the registration page.
- **Main Flow**:
  1. The user chooses a unique username during the registration process.
  2. The system verifies the uniqueness of the username.
  3. The user successfully registers with a unique username.
- **Alternate Flow**:
  1. The system prompts the user to choose another username if the chosen username is already taken.
- **Postconditions**: The user has a unique username associated with their account.

#### 1.3 Secure Password
- **Primary Actor**: User
- **Preconditions**: The user is on the registration page.
- **Main Flow**:
  1. The user creates a password containing a minimum of 15 characters, including lowercase and uppercase letters, numbers, and special characters.
  2. The system validates the strength and criteria of the password.
  3. The user successfully creates a secure password.
- **Alternate Flow**:
  1. The system prompts the user to create a password fulfilling the criteria if the entered password does not meet the requirements.
- **Postconditions**: The user has a secure password associated with their account.

### 2. Ticketing System Functions

#### 2.1 Search for Events
- **Primary Actor**: User
- **Preconditions**: The user is logged in.
- **Main Flow**:
  1. The user accesses the event search feature.
  2. The user inputs search criteria to find events.
  3. The system displays the list of events matching the criteria.
- **Postconditions**: The user can view and select events from the search results.

#### 2.2 Purchase Tickets
- **Primary Actor**: User
- **Preconditions**: The user has found an event they wish to attend.
- **Main Flow**:
  1. The user selects the event.
  2. The user chooses the number of tickets to purchase.
  3. The user proceeds to the payment section.
  4. The user completes the mock payment process.
  5. The system displays a payment success message and updates the ticket inventory.
- **Postconditions**: The user successfully purchases tickets, and the ticket inventory is updated.

## Stretch Goals

### 3.1 Google Calendar Integration
- **Primary Actor**: User
- **Preconditions**: The user has successfully purchased a ticket.
- **Main Flow**:
  1. The system offers the option to add event details to the user's Google Calendar.
  2. The user accepts and authorizes Google Calendar access.
  3. The system adds the event details to the user's Google Calendar.
- **Postconditions**: The event details are successfully added to the user's Google Calendar.

### 3.2 Seat Selection
- **Primary Actor**: User
- **Preconditions**: The event offers seated arrangements, and the user is in the ticket purchase process.
- **Main Flow**:
  1. The user views the seat map.
  2. The user selects their preferred seats.
  3. The system updates the seat map to reflect the selected seats.
- **Postconditions**: The user successfully selects seats, and the seat map is updated.

## Conclusion

This document outlines the primary use cases for the Secure Ticketing System to be developed for the College of Charleston. Each use case provides a structured overview of the different functionalities that will be implemented to offer a secure and efficient ticketing service.
