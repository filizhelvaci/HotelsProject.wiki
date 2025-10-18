# RESERVATION SERVICE 
+ In this service, checks the availability of rooms, creates new reservations, lists existing reservations and updates/deletes when necessary.
---
## **RESERVATION**
+ Stores reservation information.

### _Reservation Listing_: On this screen, reservations will be listed with the fields listed below. I should be able to make a list by filtering by the following fields.

 **Filtiring Fields**
+ Reservation Status
  - Multi Selection
+ Room Number 
  - Multi Selection
+ Booker
  - Text Search 
+ Check-in Date
  - Date Range
+ Check-out Date
  - Date Range

 **Display Fields**
+ Booker (First Name + Last Name)
+ Customer (First Name + Last Name)
+ Room Number
+ Check-in Date
+ Check-out Date
+ Status
+ Created At 
+ Updated At

### _Reservation Details_: Regarding the reservation, the reservation holder information, the reservation employee information, the reserved room information, and the reservation information will be displayed on this screen.

**Reservation Information**
+ Check-in Date
+ Check-out Date
+ Status
+ Created At
+ Created By
+ Updated At
+ Updated By

**Room Information**
+ Room Number
+ Room Type

**Booker Information**
+ First Name
+ Last Name
+ Phone Number             

**Customer Information**
+ First Name
+ Last Name
+ Phone Number
+ Email             

### _Reservation Changes_: This is the screen where all changes and movements regarding the reservation are displayed.

**Reservation Changes**
+ Change Reason
+ Old Status
+ New Status
+ Updated Time
+ Updater 

### _Reservation Create_: This screen allows you to create a new reservation for the selected room and dates. The reservation owner's name, phone number, and email address are mandatory. The reservation's staff member's information must also be entered.

**Flow:**
+ Enters employee reservation information
+ Reservation Status is CREATED
+ One Record add to ReservationHistory table

**Rules:**
+ RoomStatus must be "EMPTY" 
+ There should not be any other reservations for the same room that conflict with each other on the check-in and check-out dates.
+ When created successfully, a ReservationCreated event is published to Kafka.

**Reservation Info**
+ Room
+ Booker
+ Customer
+ Check-in Date             
+ Check-out Date
+ Status = CREATED (default)

### _Reservation Rooms Availability_:This screen checks room availability between the specified dates and, if the number of people is specified, also by number of people, and provides available rooms. A date of 2 is required. If the number of people is not specified, only those available by date should be listed.

**Parameter Fields**
+ Check-in Date          
+ Check-out Date  
+ Customer Count

**Display Fields**
+ Room Type Name             
+ Room Type Price
+ Person Count 
+ Room Size       
   
### _Reservation Update_: This screen allows updating the check-in and check-out dates of an existing reservation.

**Rules:**
+ If the room is not the same, the status information and reservation information of the old room must first be cleared.
+ Then new room and reservation info must update 
+ Reservation status can be from CREATED → CREATED / CONFIRMED / CANCELLED
+ If status = CREATED / CONFIRMED → reservation is locked for that period.
+ If status = CANCELLED → room becomes available again.
+ When status changes, corresponding Kafka events (ReservationConfirmed, ReservationCancelled) are published.

**Updatable Fields**
+ Check-in Date
+ Check-out Date
+ Room
+ Status            
                    
### _Reservation Confirm_: This service updates the reservation status to CONFIRMED when the payment for the reservation is made or finalized.In Kafka, the Reservation CONFIRMED event is published.

+ An explanation can be written regarding the change made
+ Status is set to CONFIRMED.

### _Reservation Cancel_: A reservation placed in this service must be canceled. A Reservation CANCELED event is emitted in Kafka.

+ An explanation can be written regarding the change made
+ Status is set to CANCELLED.

### _Reservation Check-in_: On this screen, hotel staff will record that the customer entered the hotel.In Kafka, the Reservation CHECK_IN event is published.

+ Check-in: Status → CHECKED_IN.

### _Reservation Check-out_: On this screen, hotel staff will record that the customer left the hotel.In Kafka, the Reservation CHECK-OUT event is published.

+ Check-out: Status → CHECKED_OUT.