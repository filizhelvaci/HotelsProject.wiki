### _Reservation Listing_: On this screen, reservations will be listed using the fields listed below. I also need to be able to filter reservations using the filter fields provided below. Displaying the reservation status in the reservation list is necessary for staff to track reservations.

**Display Fields**
+ Agent (First Name + Last Name)
+ Booker (First Name + Last Name)
+ Room Number (or Room Numbers)
+ Total Guest Count (Adult + Child)
+ PNR Number
+ Check-in Date
+ Check-out Date
+ Status
+ Created Date
+ Updated Date

**Reservation Statuses**
+ Create
+ Confirm
+ Check-in
+ Check-out
+ Cancel

**Filtering Fields**
+ Booker Last Name:
Text Search
Search must be at least 1 character and at most 20 characters.
+ Reservation Status:
Multiple Selection
Multiple selections must be made from the drop-down list.
+ Room Number:
Multiple Selections
Multiple selections must be made from the drop-down list. Direct room numbers must also be allowed.
+ Agent:
Text Search
Searchs must be made using a minimum of 1 character and a maximum of 20 characters.
+ Check-in Date:
Must be a date selected from the calendar.
If only the check-in date is selected, only bookings scheduled for check-in on that day should be displayed.
+ Check-out Date:
Must be a date selected from the calendar.
If only the check-out date is selected, only bookings scheduled for check-out on that date should be displayed.
If both check-in and check-out dates are selected, only bookings matching those two dates should be listed.

**Sort Fields**
+ Created Date: The date the reservation was made. By default, it should be sorted from newest to oldest.
+ Reservation Check-in Date: The check-in date at the hotel where the reservation was made. By default, it should be sorted from newest to oldest.
+ Booker Name and Lastname :Sort from A to Z based on the reservation's first and last names.

### _Reservation Details_: The details of the reservation selected from the reservation list should be displayed on the screen along with the following information. This screen should display the reservation owner information, reservation employee information, reserved room information, the name and surname of the responsible adult occupying the room, the number of adults staying in each room, the number of children, and the reservation information.

**Reservation Information**
+ Check-in Date
+ Check-out Date
+ Status
+ PNR Number
+ Created Date
+ Created By
+ Updated Date
+ Updated By

**Agent Information**
+ First Name
+ Last Name

**Booker Information**
+ First Name
+ Last Name
+ Phone Number
+ Email

**Room Information (Per Room)**
+ Room Number
+ Room Type

**Guest Information (Per Room)**
+ First Name
+ Last Name
+ Number of Adults
+ Number of Children
+ Children's Ages

### _Reservation Details_: On the main reservation screen, there should be a field for entering the PNR number of the reservation whose details you want to view. When you click the Find Reservation button with the PNR number entered in this field, the reservation information should be displayed with the following information: reservation owner information, reservation employee information, reserved room information, the name and surname of the responsible adult occupying this room, the number of adults staying in each room, the number of children, and reservation information.

**Reservation Information**
+ Check-in Date
+ Check-out Date
+ Status
+ PNR Number
+ Creation Date
+ Creator
+ Updated Date
+ Updated By

**Representative Information**
+ First Name
+ Last Name

**Reservation Owner Information**
+ First Name
+ Last Name
+ Phone Number
+ Email

**Room Information (Per Room)**
+ Room Number
+ Room Type

**Guest Information (Per Room)**
+ First Name
+ Last Name
+ Number of Adults
+ Number of Children
+ Children's Ages

### _Reservation Status Changes_: On the main reservation screen, we need to be able to view all changes and status changes made to a reservation using the reservation's PNR number. To do this, there should be a "Show reservation date" button. Next to this button, there should be a field for entering the PNR number. The PNR number should be entered as a 6 character, using only letters and numbers. All changes and updates related to the reservation for this PNR number should be displayed on this screen.
This screen can be used to notify the reservation owner or resolve any issues with the reservation.
For each change, there should be a field for explaining the necessity of the change and the reason or outcome.This field must be at least 3 words long.

**Reservation Status Changes**
+ PNR Number
+ Description
+ Old Status
+ New Status
+ Update Time
+ Updater

### _Reservation Room Availability_: This screen checks room availability between specified dates (by default, check-in date should be the day after the current date, and check-out date should be the day after) and lists available rooms by occupancy (by default, occupancy is 1 person). Room availability inquiries should only be made for active rooms (i.e., not under maintenance or blocked). Each room you wish to book will have a separate list of available rooms. Each listing displays the available room types for that room, including the number of rooms, room numbers, and floors.

**Parameter Fields**
+ Check-in Date
+ Check-out Date
+ Number of Guests (Adults + Children (1-17))

**Filtering Fields**
+ Adjacent rooms (n number)
+ Rooms on the same floor
+ Private Safe
+ Desk

**Viewing Areas**
----
**Room Type Information**
+ Room Type Name
+ Room Type Price
+ Number of Occupants
+ Room Size

**Room Information**
+ Number of Available Rooms
+ Room Numbers
+ Floors

