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
+ Booker's Last Name:
Text Search
Search must be at least 1 character and at most 20 characters.
+ Booking Status:
Multiple Selection
Multiple selections must be made from the drop-down list.
+ Room Number:
Multiple Selection
Multiple selections must be made from the drop-down list. Direct room numbers are also allowed.
+ Room Type:
Multiple Selection
Multiple selections must be made from the drop-down list.
+ PNR Number
Text Search
Searchs must be at least 1 character and at most 6 characters.
+ Agent:
Text Search
Searchs must be at least 1 character and at most 20 characters.
+ Check-in Date:
Must be a date selected from the calendar.
If only the check-in date is selected, only bookings scheduled for check-in on that day should be displayed.
+ Check-out Date:
Must be a date selected from the calendar.
If only the check-out date is selected, only bookings scheduled for check-out on that day should be displayed. If both check-in and check-out dates are selected, only bookings matching those two dates should be listed.

**Sort Fields**
+ Created Date: The date the reservation was made. By default, it should be sorted from newest to oldest.
+ Reservation Check-in Date: The check-in date at the hotel where the reservation was made. By default, it should be sorted from newest to oldest.
+ Booker Name and Lastname :Sort from A to Z based on the reservation's first and last names.

### _Reservation ByDays_: This screen is used by hotel management or authorized personnel to view monthly reservations and room occupancy rates and develop marketing strategies accordingly. The screen will contain the following fields. Each room should have a square, and the square should be colored according to the reservation status. Clicking on the square representing the room should display the room's reservation details.

**Viewing Areas**
+ Days of the Month (from 1 to 31 as tab)

**For Each Room**
+ Floor
+ Room Number
+ Room Type
+ Room Status ()
+ Reservation Status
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
+ There should be a field at the top of the screen displaying the dates of the day after the current date and the day after. Clicking this field will open a calendar. The check-in date must always be before the check-out date, and dates before the current date should not be selected.
+ After entering the dates, next to the date information, there should be a field where you can increase the number of guests and the number of rooms. Clicking this field will open this form. There should be a drop-down list for selecting the number of adults and children. The total number of adults cannot exceed 10, and the number of children cannot exceed 5. If the number of children is greater than 0, each child must select their age from a drop-down list. The minimum age is 0 and the maximum age is 17.
+ Prices are determined by the children's ages. The age of the children and the option to bring an extra bed are also important. Children ages 0-4 stay free, and a crib is available. Children ages 4-12 are half price, and if there are not enough beds in the room, an extra bed must be provided. Children aged 12-18 are charged full price and must have sufficient beds in the room.
+ Rooms should be added using the "Add Room" button. If a room is added, the number of guests should be entered, ensuring that at least one adult is included in the room. Once the number of rooms and occupancy is complete, close the form by clicking the "OK" button. A summary of the form information, including the number of rooms and the number of guests, should be displayed next to the date field.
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

When you click on the room you want to detail among the listed rooms, the Room Details screen should open.Clicking on the room you want to detail within the listed rooms should open the Room Details screen. If the rooms to be reserved are selected for each room and the booker approves, the next step is to click the "Create Reservation" button. A screen opens where you can enter the necessary payment method, room responsible adult information, and booker information for the reservation.

### _Create Reservation_: This screen is used to create a reservation with the selected room(s), the check-in and check-out dates used in room selection, and the number of adults and children. The booker's first and last name, phone number, email address, country, city, and address are also required on this screen. The agent's first and last name are required. For each room, the room number, the first and last name of the adult responsible for that room, and the ages of any children staying in the room are required.

+ The first and last name of an adult guest must be entered for each room booked.
+ The age information of any children staying in the room must also be entered.
+ The reservation status must be "created."

**Rules:**
+ The same person cannot make multiple reservations for the same date range.
+ The reservation owner (booker) can also be a guest.
+ A unique reservation code (PNR) must be generated for each reservation.
+ Once the reservation is successfully created, a message confirming the reservation should appear on the screen.
+ After the reservation is created, an email containing the reservation information should be sent to the guest's email address. If payment is to be made upon arrival at the hotel, the PNR number sent to the email address must be requested from the booker. If the PNR number is provided, the reservation must be confirmed.If the PNR number is not provided correctly, the email address must be checked and resubmitted. This process cannot be repeated more than three times. The reservation will be cancelled.

**Reservation Information**
+ Check-in Date
+ Check-out Date
+ Number of Adults
+ Number of Children
+ Number of Rooms
+ Reservation Date

**Agent Information**
+ First Name
+ Last Name

**Booker Information**
+ First Name
+ Last Name
+ Phone Number
+ Email
+ Country
+ City
+ Address

**Guest Information for Each Room**
+ Room Number
+ First Name
+ Last Name
+ Number of Adults
+ Children's Ages

### _Reservation Update_: Clicking the Update button on the reservation details screen will update the reservation on the same screen. However, only permitted fields can be changed. Room and date changes are not permitted here. This requires creating a new reservation. This allows you to change the room attendant's name, surname, number and ages of children, and the number of adults in each room. This allows you to change the fields allowed on the form. For these changes, contact the hotel representative and provide the reason or necessity for the change in the description field. Each change should be added to the reservation history with an explanation. If you wish to change reservation dates or rooms, you must follow the steps for creating a new reservation.

+ If Booker wishes to change check-in and check-out dates and rooms outside of the updateable fields in their reservation, a new reservation must be created. However, confirmation must not be allowed, so the same person cannot have multiple reservations for the same date. When a reservation is created, the old reservation must be canceled and made available for other reservations.
+ The new reservation must have the same PNR Number, and the changed reservation information will be notified to Booker via email.

**Reservation Information**
+ Number of Adults
+ Number of Children
+ Reservation Update Date
+ Description

**Guest Information for Each Room**
+ First Name
+ Last Name
+ Number of Adults
+ Children's Ages

**Agency Information**
+ First Name
+ Last Name

### _Reservation Confirmation_: This service completes the reservation confirmation process by clicking the Confirm button on the details screen. The reservation must be confirmed after the reservation payment is made or the reservation is finalized.

+ Confirmation is required to verify payment and confirm the reservation.
+ If the reservation is not confirmed, check-in will not be permitted.
+ Description is a required field and must be at least 30 characters long.
+ The agent must enter the payment or confirmation note for reservation confirmation.

**Reservation Information**
+ Reservation Confirmation Status
+ Description
+ Updater

### _Reservation Cancellation_: This service is used to cancel a previously made reservation. Clicking the Cancel Reservation button on the reservation details screen opens a form for entering a description. After entering a description, click the Cancel Reservation button to complete the process. Alternatively, click the Close button to close the Cancellation Description screen. In case of a cancellation request, it is mandatory to include the reason for the cancellation as an explanation. A cancellation notification will be sent to the reservation owner via email. For confirmed reservation cancellations, the full amount is non-refundable.

+ If a confirmed reservation is canceled up to one week before the check-in date, ninety percent of the amount will be refunded.
+ If a confirmed reservation is canceled one week or less before the check-in date, eighty percent of the amount will be refunded.
+ If a confirmed and checked-in guest wishes to cancel the reservation, only half of the remaining amount, excluding the day of stay, will be refunded.
+ An explanation is required regarding the reservation cancellation. After the above checks for reservation cancellation are completed, the reservation holder will be notified and, if approved, the reservation will be canceled.

**Reservation Information**
+ Description
+ Updater
### _Reservation Check-in_: This service is used to determine the status of a guest's reservation by clicking the "Check-in" button on the Reservation details screen when they check in.

+ If there are multiple room reservations, it is marked if guests have arrived in all rooms. Guests of all rooms must wait for this check-in. However, the name and surname of the responsible person, which is updated with each guest's arrival, must be entered in the description field.
+ If there is any detail or an extreme situation regarding the guest's check-in, it must be added in the description field.

**Reservation Information**
+ Description
+ Updater

### _Reservation Check-out_: This service is used to indicate the status of a guest's reservation by clicking the "Check-out" button on the Reservation details screen when they check out.

+ If multiple rooms have been checked in, all rooms must be vacated upon check-out. However, if each room leaves at different times, the check-out times and the names and surnames of the room managers must be entered in the description field each time. When all rooms have been checked out, the "Checkout" button should be used.
+ If there is any information that needs to be noted upon checkout, this information should be entered in the description field.

**Reservation Information**
+ Description
+ Updater