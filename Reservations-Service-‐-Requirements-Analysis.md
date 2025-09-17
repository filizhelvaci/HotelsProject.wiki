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

### _Reservation Details_: Detailed information of the reservation will be displayed on this screen.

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

### _Reservation Create_: On this screen, a new reservation can be created for a selected room and dates.

+ Room
+ Booker
+ Customer
+ Check-in Date             
+ Check-out Date
+ Status = CREATED (default)

**Rules:**
+ Room must be available between check-in and check-out dates.
+ Reservation cannot overlap with an existing confirmed reservation.
+ When created successfully, a ReservationCreated event is published to Kafka.

### _Reservation Rooms Availability_: On this screen, the availability of rooms between the given dates is checked and available rooms are brought.

**Parameter Fields**
+ Check-in Date             
+ Check-out Date 

**Display Fields**
+ Room Type Name             
+ Room Type Price
+ Person Count 
+ Room Size       
   
### _Reservation Update_: This screen allows updating the check-in and check-out dates of an existing reservation.

**Updatable Fields**
+ Check-in Date
+ Check-out Date
+ Status (from CREATED → CONFIRMED or CANCELLED)             

**Rules:**
+ If status = CONFIRMED → reservation is locked for that period.
+ If status = CANCELLED → room becomes available again.
+ When status changes, corresponding Kafka events (ReservationConfirmed, ReservationCancelled) are published.
                    
### _Reservation Cancel_: A reservation placed in this service must be canceled. A Reservation Cancelled event is emitted in Kafka.

+ Status is set to CANCELLED.

### _Reservation Check-in_: On this screen, hotel staff will record that the customer entered the hotel.

+ Check-in: Status → CHECKED_IN.

### _Reservation Check-out_: On this screen, hotel staff will record that the customer left the hotel.

+ Check-out: Status → CHECKED_OUT.