# RESERVATION SERVICE 
+ In this service, checks the availability of rooms, creates new reservations, lists existing reservations and updates/deletes when necessary.
---
## **RESERVATION -  GUEST BOOKER**
+ Stores reservation information for guest booker.

### _Create Reservation_: This screen allows you to create a new reservation based on the number of guests and rooms available between the selected dates. The reservation owner's first and last name, phone number, and email address are required. For each room, the first and last name of the responsible adult scheduled to stay in the room and the ages of the children staying in the room are required.

+ Check-in and check-out dates are required.
+ Guests can request that rooms be adjacent to each other.
+ Guests can request that rooms be on the same floor.
+ Guests must be able to request amenities such as a desk and a safe in the room.
+ If there is more than one adult, there should be an option to add rooms.
+ If the number of rooms increases, at least one adult must be in each room.
+ The number of adults and children must be entered for each room.
+ If there are children, the ages of the children in each room must be entered.
+ A maximum of five children can stay in a room.
+ Prices are determined by the children's ages. The children's ages and the option to bring an extra bed are also important. Children ages 0-4 stay free, and cribs are available. Children aged 4-12 are charged half price, and if there are not enough beds in the room, an extra bed must be provided. Children aged 12-18 are charged full price, and the number of beds in the room must be sufficient.
+ If the number of guests exceeds the capacity of the hotel's largest room, a warning will be given, and an increase in the number of rooms is recommended. If possible, the number and layout of rooms should be adjusted according to the number of adults and children.
+ Available rooms are listed for each room reservation, and room details can be viewed from these lists. The designated room is reserved.
+ If you wish to book more than one room, the first room is reserved first, followed by the remaining rooms.
+ For an ongoing reservation, the first and last name of an adult guest must be entered for each room reserved.
+ The reservation status will be changed to "created."

**Rules:**
+ The check-in date cannot be later than the check-in date.
+ The check-out date must be later than the check-in date.
+ The same person cannot make multiple reservations for the same date range.
+ The reservation owner (booker) can also be a guest.
A unique reservation number (PNR) must be created for each reservation.
There must be no other reservations for the same room with overlapping check-in and check-out dates.
Each room must be listed with a separate availability check.
If any guest requests were marked before the reservation, these must also be considered for listing.
After the reservation is successfully created, a message confirming the reservation's success should appear on the screen.
After the reservation is created, an email containing the reservation information should be sent to the guest's email address.This email should also include information about contacting the hotel to cancel or change the reservation and information about the pricing policy.

**Reservation Information**
+ Check-in Date
+ Check-out Date
+ Number of Adults
+ Number of Children
+ Number of Rooms

**Booker Information**
+ First Name
+ Last Name
+ Phone Number
+ Email

**Guest Information for Each Room**
+ First Name
+ Last Name
+ Number of Adults
+ Children's Ages

---

## **RESERVATION - MANAGEMENT PANEL**
+ Stores reservation information.

### _Reservation Listing_: On this screen, reservations will be listed with the fields listed below. I should be able to make a list by filtering by the following fields.

 **Filtiring Fields**
+ Booker Last Name
  - Text Search
+ Reservation Status
  - Multi Selection
+ Room Number 
  - Multi Selection
+ Agent
  - Text Search 
+ Check-in Date
  - Date Range
+ Check-out Date
  - Date Range

 **Display Fields**
+ Agent (First Name + Last Name)
+ Booker (First Name + Last Name)
+ Room Number(Or Room Numbers)
+ Total Guest Count(Adult + Kids)
+ PNR Number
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
+ PNR Number
+ Created At
+ Created By
+ Updated At
+ Updated By

**Agent Information**
+ First Name
+ Last Name           

**Booker Information**
+ First Name
+ Last Name
+ Phone Number
+ Email      
       
**Room Information(For Every Room)**
+ Room Number
+ Room Type

**Guest Information(For Every Room)**
+ First Name
+ Last Name
+ Adult Count
+ Kids Ages             

### _Reservation Status Changes_: This screen displays all changes and actions related to the reservation. These changes can be used to notify the reservation owner if there is a problem with the reservation or to resolve the issue.

**Reservation Status Changes**
+ PNR Number
+ Description
+ Old Status
+ New Status
+ Update Time
+ Updater

### _Reservation Create_: This screen allows you to create a new reservation based on the number of guests and rooms provided between the selected dates. The reservation owner's first and last name, phone number, and email address are required. The booking agent's first and last name are required. For each room, the room number, the first and last name of the adult checking in, and the ages of any children staying in the room are required.

+ Check-in and check-out dates are required.
+ Guests can request that rooms be adjacent to each other.
+ Guests can request that rooms be on the same floor.
+ Guests must be able to request amenities such as a desk and a safe in the room.
+ If there is more than one adult, there should be an option to add rooms.
+ If the number of rooms increases, there must be at least one adult in each room.
+ The number of adults and children must be entered for each room.
+ If there are children, the ages of the children in each room must be entered.
+ A maximum of five children can be accommodated in a room.
+ Prices are determined by the children's ages. The children's ages and the option to bring an extra bed are also important. Children aged 0-4 stay free of charge, and a cot is available for use. Children aged 4-12 are charged half price, and if there are not enough beds in the room, an extra bed must be provided. Children aged 12-18 are charged full price, and the number of beds in the room must be sufficient.
+ If the number of guests exceeds the capacity of the hotel's largest room, a warning will be given, and an increase in the number of rooms will be suggested. If possible, the number and layout of rooms should be adjusted according to the number of adults and children.
+ For each room reservation, the available rooms are listed, and room details can be viewed from these lists. The designated room is reserved.
+ If you wish to book multiple rooms, the first room is booked first, followed by the remaining rooms.
+ For a running reservation, the name and surname of an adult guest must be entered for each room reserved.
+ The reservation status will be changed to "created."

**Rules:**
+ The check-in date cannot be past the date.
+ The check-out date must be after the check-in date.
+ The same person cannot make multiple reservations for the same date range.
+ The reservation owner (booker) can also be the guest
+ Each reservation requires a unique reservation code (PNR) to be created.
+ There must be no other reservations for the same room with overlapping check-in and check-out dates. + Each room must be listed with a separate availability check.
+ If any customer requests were marked before the reservation, these should also be considered for listing.
+ After the reservation is successfully created, a message should appear on the screen confirming the reservation's success.
+ After the reservation is created, an email containing the reservation information should be sent to the guest's email address.

**Reservation Information**
+ Check-in Date
+ Check-out Date
+ Adult Count
+ Kids Count
+ Room Count
+ Reservation date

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
+ Adult Count
+ Kids Ages           

### _Reservation Room Availability_: This screen checks room availability between specified dates (by default, check-in date should be the day after the current date, and check-out date should be the day after) and lists available rooms by occupancy (by default, occupancy is 1 person). Room availability inquiries should only be made for active rooms (i.e., not under maintenance or blocked). Each room will be listed separately.Each listing will display the available room types, including the number of rooms available for that room type, room numbers, and floors.

**Parameter Fields**
+ Check-in Date
+ Check-out Date
+ Guest Count( Adult + kids(+12))

**Filtering Fields**
+ Adjacent rooms (n units)
+ Rooms on the same floor
+ Private Safe
+ Desk


**Viewing Fields**

**Room Type Information**
+ Room Type Name
+ Room Type Price
+ Number of Occupants
+ Room Size

**Room Information**
+ Available Room Count
+ Room Numbers
+ Floors

### _Reservation Update_: This screen allows you to request room changes for an existing reservation, make changes to check-in and check-out dates, or update the reservation with an additional room table.

+ If either the check-in or check-out date has changed, availability for the same room for those dates should be checked. If available, the same room should be reserved for the requested dates.
+ If the same room is not available, requests for the requested dates, number of guests, or additional rooms (if applicable) are accepted, and a new reservation is created.
+ The old reservation is canceled, making it available for future reservations.
+ Changed reservation information is notified to the reservation owner via email.

**Updatable Fields**
+ Check-in Date
+ Check-out Date
+ Description
+ Room(s)
+ Rooom Count
+ Ages of children
+ Adults Count
+ Guest First Name and Last Name (for every Room)
+ Updater
                    
### _Reservation Confirmation_: This service allows the reservation to be confirmed after the reservation payment is made or the reservation is completed. 

+ Confirmation is required for payment verification and finalization of the reservation. 
+ If the reservation is not confirmed, check-in at the hotel is not permitted. 
+ The reservation confirmation is displayed on the screen. 
+ The description is a required field and must be at least 30 characters long.
+ Agent should enters the payment or confirmation note for reservation confirmation.

**Reservation Information**
+ Description
+ Updater

### _Reservation Cancellation_: This service is used to cancel a previously made reservation. In the event of a cancellation request, the reason for the cancellation must be included as an explanation. The reservation will be canceled. The reservation owner will be notified of the cancellation via email. For confirmed reservation cancellations, the full amount is non-refundable.

+ If a confirmed reservation is canceled up to one week before check-in, ninety percent of the fee will be refunded.
+ If a confirmed reservation is canceled one week or less before check-in, eighty percent of the fee will be refunded.
+ If a confirmed and checked-in guest wishes to cancel the reservation, only half of the remaining amount will be refunded, minus the day of stay.
+ An description regarding the reservation cancellation is required.
+ After the above checks are completed for the reservation cancellation, the booker will be notified, and if they confirm, the reservation will be canceled.

**Reservation Information**
+ Description
+ Updater          

### _Reservation Check In_: This service is used when the guest checks in.

+ If there is more than one reserved room, all of them will be marked upon check-in.
+ If more than one room is reserved, the name and surname of each guest should be entered in the description field.
+ If there is any important detail regarding the guest's check-in, it should be included in the description field.

**Reservation Information**
+ Description
+ Updater

### _Reservation Check-out_: This service is used when a guest checks out of the hotel.

+ If there is more than one room reserved and checked in, all of them must be used when checking out.
+ If there is more than one room reserved and checked in, the name and surname of the guest checking out must be entered in the description field when checking out from any of the rooms.
+ If there is a note that needs to be noted upon checkout, this information must be entered in the description field.

**Reservation Information**
+ Description
+ Updater