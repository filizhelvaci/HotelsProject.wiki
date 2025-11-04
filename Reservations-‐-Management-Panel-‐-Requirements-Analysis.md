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

### _Finding Available Rooms for Reservations_: This screen is used by hotel staff when creating a reservation on the main reservation page.

**Requirements for Reservations**  
+ At the top of the screen, there should be a field showing the dates of the day after the current date and the day after that. Clicking on these fields should open a calendar. The check-in date should always be before the check-out date, and the selection of dates before the current date should be prohibited.
+ After entering the dates, there should be a field next to the date information where you can increase the number of guests and the number of rooms. Clicking this field should open this form. There should be a drop-down list for selecting the number of adults and children. The total number of adults should not exceed 10. The number of children should not exceed 5. Rooms should be added using the "Add Room" button. If a room is added, the number of guests should be entered, ensuring that at least one adult is included in the room. Once the number of rooms and occupancy is complete, close the form by clicking the "OK" button. A summary of the form information, including the number of rooms and the number of guests, should be displayed next to the date field.
+ If the booker has any special requests for the rooms, they should inform the agent. The special requests form for rooms should be opened and filled out, with options such as:
    - Rooms must be adjacent to each other
    - Rooms must be on the same floor
    - Rooms must have a work desk
    - Rooms must have a private safe.

**Room Fetching Action**
+ When you click the "Fetch Rooms" button, another screen should open. At the top of this screen, there should be room numbers and tabs for those rooms. Each room tab should list rooms with the desired room features (check-in date, check-out date, number of guests, and special requests). Room availability inquiries should only be made for active rooms (i.e., not under maintenance or blocked). Each room you wish to book will have a separate list of available rooms. Each listing should also display the number of rooms by room type, room numbers, and floors.

**Parameter Fields**
+ Check-in Date
+ Check-out Date
+ Number of Guests (Adults + Children (1-17))
+ Number of Room 

**Filtering Fields**
+ Adjacent rooms (n number)
+ Rooms on the same floor
+ Private Safe
+ Desk

**Viewing Areas**
**Room Type Information**
+ Room Type Name
+ Room Type Price
+ Number of Occupants
+ Room Size

**Room Information**
+ Number of Available Rooms
+ Room Numbers
+ Floors
