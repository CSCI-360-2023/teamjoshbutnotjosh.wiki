# User Registration/Login

## Use Case 1.1: User Registration

| Name         | Content |
|--------------|---------|
| Operation    | `registerUser(string: username, string: password)` |
| Cross References | • username: The desired username provided by the user. <br> • password: The password provided by the user. |
| Preconditions | 1. The user is on the registration page. <br> 2. The system is accessible and operational. |
| Postconditions | 1. If successful, a new user account is created and a confirmation email is sent. <br> 2. If unsuccessful, an error message is displayed. |

---

## Use Case 1.2: Secure User Login/Auth

| Name         | Content |
|--------------|---------|
| Operation    | `loginUser(string: username, string: password)` |
| Cross References | • username: The username provided by the user. <br> • password: The password provided by the user. |
| Preconditions | 1. The user is on the login page. <br> 2. The username and password correspond to a valid and registered user. |
| Postconditions | 1. If login credentials are valid, the user gains access to their account. <br> 2. If unsuccessful, an error message is displayed. |

---

# System Features

## Use Case 2.1: Search for Events

| Name         | Content |
|--------------|---------|
| Operation    | `searchEvents(string: criteria, string: filters, string: sort)` |
| Cross References | • criteria: Search criteria entered by the user. <br> • filters: Filters applied by the user. <br> • sort: Sorting option chosen by the user. |
| Preconditions | 1. Database includes events. <br> 2. User has permission to search events. |
| Postconditions | 1. The operation provides the user with a list of appropriate events. <br> 2. If no events match the criteria, a message is displayed. |

---

## Use Case 2.2: View Event Details

| Name         | Content |
|--------------|---------|
| Operation    | `viewEventDetails(int: eventID)` |
| Cross References | • eventID: The unique identifier of the event to be viewed. |
| Preconditions | 1. The user is on the event listings page. |
| Postconditions | 1. User successfully navigates to and views the Event Details page. |

---

## Use Case 2.3: Purchase Tickets

| Name         | Content |
|--------------|---------|
| Operation    | `purchaseTickets(int: eventID, int: quantity, object: paymentDetails)` |
| Cross References | • eventID: The unique identifier of the event. <br> • quantity: Number of tickets to purchase. <br> • paymentDetails: Payment information. |
| Preconditions | 1. The user is logged in. <br> 2. The eventID corresponds to a valid event. <br> 3. Tickets are available for the event. <br> 4. User has valid payment information. |
| Postconditions | 1. If successful, tickets are purchased and a confirmation message is displayed. <br> 2. If unsuccessful, an error message is displayed. |

---

## Use Case 2.4: Process Mock Payment

| Name         | Content |
|--------------|---------|
| Operation    | `processMockPayment(int: amount, string: paymentMethod)` |
| Cross References | • amount: The total cost of the tickets. <br> • paymentMethod: The payment method chosen by the user. |
| Preconditions | 1. The user is on the Event Details page. <br> 2. The user has selected tickets to purchase. |
| Postconditions | 1. If successful, the mock payment is processed and confirmed. <br> 2. If unsuccessful, an error message is displayed. |

---

## Use Case 2.5: Update Ticket Inventory

| Name         | Content |
|--------------|---------|
| Operation    | `updateTicketInventory(int: eventID, int: quantity)` |
| Cross References | • eventID: The unique identifier of the event. <br> • quantity: Number of tickets sold. |
| Preconditions | 1. Tickets have been successfully purchased. <br> 2. System administrator or event organizer is logged in. |
| Postconditions | 1. The ticket inventory is updated accurately. |

---

## Use Case 2.6: Send Order Confirmation

| Name         | Content |
|--------------|---------|
| Operation    | `sendOrderConfirmation(int: userID, int: orderID)` |
| Cross References | • userID: The unique identifier of the user. <br> • orderID: The unique identifier of the order. |
| Preconditions | 1. The user has successfully completed a ticket purchase. |
| Postconditions | 1. The user receives an order confirmation, tickets, and QR code via email and/or text in a specified format (e.g., PDF, text). |

---

## Use Case 2.7: Verify QR Code

| Name         | Content |
|--------------|---------|
| Operation    | `verifyQRCode(string: QRCode)` |
| Cross References | • QRCode: The QR code presented by the user. |
| Preconditions | 1. The user has a valid ticket and QR code for the event. |
| Postconditions | 1. If the QR code is valid, the user is granted entry to the event. <br> 2. If the QR code is invalid, an alert is displayed to the staff. |

---

# Additional Operation Contracts

## Additional Operation Contract 1: Update User Information

| Name         | Content |
|--------------|---------|
| Operation    | `updateUserInfo(int: userID, object: newUserInfo)` |
| Cross References | • userID: The unique identifier of the user. <br> • newUserInfo: An object containing updated user information such as name, email, etc. |
| Preconditions | 1. The userID corresponds to a valid and registered user in the system. <br> 2. The user is logged in. |
| Postconditions | 1. The user's information is updated in the system. <br> 2. A confirmation or alert is sent to the user. |

---

## Additional Operation Contract 2: Change User Password

| Name         | Content |
|--------------|---------|
| Operation    | `changeUserPassword(int: userID, string: oldPassword, string: newPassword)` |
| Cross References | • userID: The unique identifier of the user. <br> • oldPassword: The current password. <br> • newPassword: The new password. |
| Preconditions | 1. The userID corresponds to a valid and registered user in the system. <br> 2. The oldPassword matches the current password in the system. |
| Postconditions | 1. The user's password is updated in the system. <br> 2. A confirmation or alert is sent to the user. |

---

## Additional Operation Contract 3: Delete User Account

| Name         | Content |
|--------------|---------|
| Operation    | `deleteUserAccount(int: userID, string: userPassword)` |
| Cross References | • userID: The unique identifier of the user. <br> • userPassword: The current password of the user. |
| Preconditions | 1. The userID corresponds to a valid and registered user in the system. <br> 2. The userPassword matches the current password in the system. |
| Postconditions | 1. The user's account is deleted from the system. |

---

## Additional Operation Contract 4: Add Event

| Name         | Content |
|--------------|---------|
| Operation    | `addEvent(object: eventDetails)` |
| Cross References | • eventDetails: An object containing all the details of the event to be added. |
| Preconditions | 1. The system administrator or event organizer is logged in. |
| Postconditions | 1. A new event is added to the system. <br> 2. Event listings are updated. |

---

## Additional Operation Contract 5: Update Event

| Name         | Content |
|--------------|---------|
| Operation    | `updateEvent(int: eventID, object: updatedEventDetails)` |
| Cross References | • eventID: The unique identifier of the event. <br> • updatedEventDetails: An object containing updated event details. |
| Preconditions | 1. The eventID corresponds to a valid and existing event in the system. <br> 2. The system administrator or event organizer is logged in. |
| Postconditions | 1. The event details are updated in the system. <br> 2. Event listings are updated. |

---

## Additional Operation Contract 6: Delete Event

| Name         | Content |
|--------------|---------|
| Operation    | `deleteEvent(int: eventID)` |
| Cross References | • eventID: The unique identifier of the event. |
| Preconditions | 1. The eventID corresponds to a valid and existing event in the system. <br> 2. The system administrator or event organizer is logged in. |
| Postconditions | 1. The event is deleted from the system. <br> 2. Event listings are updated. |

---

## Additional Operation Contract 7: Send Notifications

| Name         | Content |
|--------------|---------|
| Operation    | `sendNotification(int: userID, string: notificationType, object: notificationDetails)` |
| Cross References | • userID: The unique identifier of the user. <br> • notificationType: The type of notification (e.g., "Low Ticket Alert", "New Event"). <br> • notificationDetails: An object containing the details of the notification. |
| Preconditions | 1. The userID corresponds to a valid and registered user in the system. <br> 2. The types of notifications that can be sent are predefined. |
| Postconditions | 1. A notification is sent to the user via a specified medium (e.g., email, in-app). |

