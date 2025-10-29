# RESERVATION SERVICE 
+ In this service, checks the availability of rooms, creates new reservations, lists existing reservations and updates/deletes when necessary.
---
## **RESERVATION**
+ Stores reservation information.

### _Reservation Listing_: On this screen, reservations will be listed with the fields listed below. I should be able to make a list by filtering by the following fields.

 **Filtiring Fields**
+ Guest Last Name
  - Text Search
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
+ Guest (First Name + Last Name)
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

**Guest Information**
+ First Name
+ Last Name
+ Phone Number
+ Email             

### _Reservation Status Changes_: This is the screen where all changes and movements regarding the reservation are displayed.

**Reservation Status Changes**
+ Description
+ Old Status
+ New Status
+ Updated Time
+ Updater 

### _Reservation Create_: This screen allows you to create a new reservation for the selected room and dates. The reservation owner's name, phone number, and email address are mandatory. The reservation's staff member's information must also be entered.

+ The number of adults and children must be entered for each room.
+ If the number of adults is more than 1, there should be an option to add more rooms.
+ If there are children, the ages of the children in each room should be requested.
+ Booker may request that rooms be adjacent to each other.
+ Booker may request that rooms be on the same floor.
+ If the number of rooms increases, there must be at least one adult in each room.
+ No more than 5 children should be allowed in a room.
+ Fees are determined by the children's ages. The age of the children also matters, as does the option to bring an extra bed. Ages 0-4 are completely free, and a baby cot can be used. Ages 4-12 are charged half price, and if there aren't enough beds in the room, an extra bed must be provided. Ages 12-18 are charged full price, and the number of beds in the room must be sufficient.
+ If the number of people exceeds the capacity of the hotel's largest room, a warning should be issued and an increase in the number of rooms should be recommended. If possible, the number and layout of rooms should be adjusted according to the number of adults and children.
+ Enters agent reservation information
+ Reservation status should be changed to created

**Rules:**
+ Available rooms should be listed
+ There should not be any other reservations for the same room that conflict with each other on the check-in and check-out dates.
+ Once created successfully, a message should appear on the screen that the reservation was created successfully.

**Reservation Information**
+ Check-in Date
+ Check-out Date
+ Adult Count
+ Kids Count
+ Room Count

**Agent Information**
+ First Name
+ Last Name          

**Booker Information**
+ First Name
+ Last Name
+ Phone Number
+ Email      

**Guest Information For Every Room**
+ Room Number
+ First Name
+ Last Name 
+ Kids Ages           

### _Reservation Rooms Availability_:This screen checks room availability between the specified dates and, if the number of people is specified, also by number of people, and provides available rooms. A date of 2 is required. If the number of people is not specified, only those available by date should be listed.If the number of people is not given when checking available rooms, at least one person must be selected.Also, the number of people should not exceed the capacity of the largest room.

**Parameter Fields**
+ Check-in Date          
+ Check-out Date  
+ Guest Count
+ Room Count

**Display Fields**
+ Room Type Name             
+ Room Type Price
+ Person Count 
+ Room Size       
   
### _Reservation Update_: This screen allows you to update room change requests or changes made to the check-in and check-out dates of an existing reservation.

**Rules:**
+ If room information has changed, the old room's reservation information must first be cleared. The reservation's status must be canceled so it can be used for another reservation.
+ Then, the new room and reservation information must be updated. The reservation status must be updated to "created."
+ Changes to the reservation and the new reservation information must be displayed on the screen.

**Updatable Fields**
+ Check-in Date
+ Check-out Date
+ Room            
                    
### _Reservation Confirm_: This service ensures that the reservation is confirmed once the payment for the reservation is made or the reservation is completed.The confirmation of the reservation is displayed on the screen.

+ User optionally enters payment or confirmation note

### _Reservation Cancel_: This service cancels any previously made reservations. If a cancellation is requested, the reservation is canceled for a specific reason. Once the process is complete, a screen will display a notification that the reservation has been canceled.

+ A description must be written regarding the reservation cancellation.

### _Reservation Check-in_:This service is used when a guest checks in to the hotel. A notification is sent to other units regarding this.

+ If there is a statement that the guest wants to share with other units when they check in to the hotel, it should be written and reported here.

### _Reservation Check-out_: This service is used when a guest leaves the hotel. Other units must be notified that the guest has checked out.

+ If the guest has a statement that he/she would like to share with other units upon check-out, it should be written here and reported.