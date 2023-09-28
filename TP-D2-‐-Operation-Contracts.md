<h1>User Registration/Login</h1>
<h3><strong>Use Case 1.1: User Registration</strong></h3>


Name | Content
-- | --
Operation | registerUser(string: username, string: password)
Cross References | • username: The desired username provided by the user. <br> • password: The password provided by the user.
Preconditions | 1. The user is on the registration page. <br> 2. The system is accessible and operational.
Postconditions | 1. If successful, a new user account is created. <br> 2. If unsuccessful, an error message is displayed.


---

<h3><strong>Use Case 1.2: Secure User Login/Auth</strong></h3>


Name | Content
-- | --
Operation | loginUser(string: username, string: password)
Cross References | • username: The username provided by the user. <br> • password: The password provided by the user.
Preconditions | 1. The user is on the login page. <br> 2. The username and password correspond to a valid and registered user.
Postconditions | 1. If login credentials are valid, the user gains access to their account. <br> 2. If unsuccessful, an error message is displayed.

---
---
<h1>System Features</h1>
---
<h3><strong>Use Case 2.1: Search for Events</strong></h3>


Name | Content
-- | --
Operation | searchEvents(string: criteria, string: filters, string: sort)
Cross References | • criteria: Search criteria entered by the user. <br> • filters: Filters applied by the user. <br> • sort: Sorting option chosen by the user.
Preconditions | 1. Database includes events. <br> 2. User has permission to search events.
Postconditions | 1. The operation provides the user with a list of appropriate events.

---

<h3><strong>Use Case 2.2: View Event Details</strong></h3>


Name | Content
-- | --
Operation | viewEventDetails(int: eventID)
Cross References | • eventID: The unique identifier of the event to be viewed.
Preconditions | 1. The user is on the event listings page.
Postconditions | 1. User successfully navigates to and views the Event Details page.


<hr>


<h3><strong>Use Case 2.3: Purchase Tickets</strong></h3>


Name | Content
-- | --
Operation | purchaseTickets(int: eventID, int: quantity, object: paymentDetails)
Cross References | • eventID: The unique identifier of the event. <br> • quantity: Number of tickets to purchase. <br> • paymentDetails: Payment information.
Preconditions | 1. The user is logged in. <br> 2. The eventID corresponds to a valid event. <br> 3. Tickets are available for the event.
Postconditions | 1. If successful, tickets are purchased and a confirmation message is displayed. <br> 2. If unsuccessful, an error message is displayed.


<hr>

<h3><strong>Use Case 2.4: Process Mock Payment</strong></h3>


Name | Content
-- | --
Operation | processMockPayment(int: amount, string: paymentMethod)
Cross References | • amount: The total cost of the tickets. <br> • paymentMethod: The payment method chosen by the user.
Preconditions | 1. The user is on the Event Details page. <br> 2. The user has selected tickets to purchase.
Postconditions | 1. If successful, the mock payment is processed and confirmed. <br> 2. If unsuccessful, an error message is displayed.


<hr>
<h3><strong>Use Case 2.5: Update Ticket Inventory</strong></h3>


Name | Content
-- | --
Operation | updateTicketInventory(int: eventID, int: quantity)
Cross References | • eventID: The unique identifier of the event. <br> • quantity: Number of tickets sold.
Preconditions | 1. Tickets have been successfully purchased.
Postconditions | 1. The ticket inventory is updated accurately.


<hr>
<h3><strong>Use Case 2.6: Send Order Confirmation</strong></h3>


Name | Content
-- | --
Operation | sendOrderConfirmation(int: userID, int: orderID)
Cross References | • userID: The unique identifier of the user. <br> • orderID: The unique identifier of the order.
Preconditions | 1. The user has successfully completed a ticket purchase.
Postconditions | 1. The user receives an order confirmation, tickets, and QR code via email and/or text.

<hr>
<h3><strong>Use Case 2.7: Verify QR Code</strong></h3>


Name | Content
-- | --
Operation | verifyQRCode(string: QRCode)
Cross References | • QRCode: The QR code presented by the user.
Preconditions | 1. The user has a valid ticket and QR code for the event.
Postconditions | 1. If the QR code is valid, the user is granted entry to the event. <br> 2. If the QR code is invalid, an alert is displayed to the staff.




