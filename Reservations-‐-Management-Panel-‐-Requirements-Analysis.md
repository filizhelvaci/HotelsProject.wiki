### _Reservation Listing_: On this screen, listings will be made using the fields below. Additionally, reservations should be filterable using the filter fields. Sorting should be possible according to the provided fields. To allow staff to track reservations, the reservation status must be displayed in the reservation list.

**Display Fields**
+ Agent (First Name + Last Name)
+ Reservation Owner (First Name + Last Name)
+ Room Number (or Room Numbers)
+ Total Guest Count (Adult + Child)
+ Reservation Code
+ Check-in Date
+ Check-out Date
+ Reservation Status
+ Creation Date
+ Update Date

**Reservation Statuses**
+ Create
+ Confirm
+ Check-in
+ Check-out
+ Cancel

**Filtering Fields**
+ Reservation Owner’s Last Name:
Text Search
The search must contain at least 1 character and at most 20 characters.
+ Reservation Status:
Multiple Selection
Multiple selections must be made from the dropdown list.
+ Room Number:
Multiple Selection
Multiple selections must be made from the dropdown list. Direct room number input is also allowed.
+ Room Type:
Multiple Selection
Multiple selections must be made from the dropdown list.
+ Reservation Code:
Text Search
Searches must contain at least 1 character and at most 6 characters.
+ Agent:
Text Search
Searches must contain at least 1 character and at most 20 characters.
+ Check-in Date:
Must be a date selected from the calendar.
If only the check-in date is selected, only the reservations planned to check in on that day should be displayed.
+ Check-out Date:
Must be a date selected from the calendar.
If only the check-out date is selected, only the reservations planned to check out on that day should be displayed.
If both check-in and check-out dates are selected, all reservations with stays between these two dates should be listed.

**Sort Fields**
+ Creation Date: The date the reservation was made. By default, it should be sorted from newest to oldest.
+ Reservation Check-in Date: The date of the guest’s check-in to the hotel. By default, it should be sorted from newest to oldest.
+ Reservation Owner’s First and Last Name: Sort alphabetically from A to Z according to the agent’s first and last name.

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

### _Reservation Status Changes_: There should be a “Get Reservation Status Changes” button on the reservation detail screen. When clicked, all changes and updates related to the reservation should be displayed on this screen.
This screen can be used to inform the reservation owner or to resolve issues related to the reservation.
For each change, there must be a description field explaining the necessity, reason, or result of the change.
This field should be mandatory for reservation cancellations, confirmation and updates, and optional for Check-In and Check-Out status changes.

**Reservation Status Changes**
+ Reservation Code
+ Description
+ Old Status
+ New Status
+ Update Time
+ Updater

### _Finding Available Rooms for Reservations_: This screen is used by hotel staff when creating a reservation on the main reservation page.

**Requirements for Reservations**  
+ At the top of the screen, there should be a field displaying the dates for the day after the current date and the following day. When you click this field, a calendar should open. The check-in date must always be before the check-out date, and dates earlier than the current date should not be selectable.
+ After entering the dates, there should be a section next to the date information where you can increase the number of guests and rooms. When this area is clicked, a form should open. There should be dropdown lists to select the number of adults and children. The total number of adults cannot exceed 10, and the number of children cannot exceed 5. If the number of children is greater than 0, there should be dropdown lists to select the age of each child, and an age must be selected for every child. The minimum age is 0, and the maximum is 17.
+ Prices are determined based on the ages of the children. The children’s ages and the option to request an extra bed are also important. Children aged 0–4 can stay for free and a baby cot is available. Children aged 4–12 stay at half price, and if there are not enough beds in the room, an extra bed must be provided. Children aged 12–18 are charged the full rate, and there must be enough beds in the room to accommodate them.
+ Rooms should be added using the “Add Room” button. When adding a room, the number of guests must be entered in a way that ensures at least one adult per room. After setting the room count and occupancy, click the “Confirm” button to close the form. Next to the date field, a summary of the form information, including the number of rooms and guests, should be displayed.
+ If the person making the reservation has special requests related to the rooms, they should inform the agent. The special request form for rooms should open with the following options and must be filled in accordingly:
    - Rooms must be adjacent to each other
    - Rooms must be on the same floor
    - Rooms must have a work desk
    - Rooms must have a private safe.

**Room Fetching Action**
+ When you click the "Fetch Rooms" button, another screen should open. At the top of this screen, there should be room numbers and tabs for those rooms. Each room tab should list rooms with the desired room features (check-in date, check-out date, number of guests, and special requests). Room availability inquiries should only be made for active rooms (i.e., not under maintenance or blocked). Each room you wish to book will have a separate list of available rooms. Each listing should also display the number of rooms by room type, room numbers, and floors.

**Parameter Fields**
+ Check-in Date
+ Check-out Date
+ Guest Count (Adults + Children (1-17))
+ Room Count

**Filtering Fields**
+ Adjacent rooms (n number)
+ Rooms on the same floor
+ Private Safe
+ Desk

**Viewing Areas**
**Room Type Information**
+ Room Type Name
+ Room Type Price
+ Guest Count
+ Room Size

**Room Information**
+ Number of Available Rooms
+ Room Numbers
+ Floors

When you click on a room from the listed rooms to view its details, the Room Detail screen should open.
If the rooms to be reserved have been selected and the person making the reservation has confirmed, the next step is to click the “Create Reservation” button.A screen will then open where you can enter the required payment method, the information of the responsible adult for the room, and the details of the person making the reservation.

### _Create Reservation_: This screen is used to create a reservation with the selected room(s), the check-in and check-out dates used in room selection, and the number of adults and children. The reservation owner's first and last name, phone number, email address, country, city, and address are also required on this screen. The agent's first and last name are required. For each room, the room number, the first and last name of the adult responsible for that room, and the ages of any children staying in the room are required.When creating a reservation, if a reservation is made for only one room, the reservation holder information for that room must be entered in the guest name and surname field.

+ There must be at least one adult in each room
+ The first and last name of an adult guest must be entered for each room booked.
+ The age information of any children staying in the room must also be entered.
+ The reservation status must be "created."

**Rules:**
+ The same reservation Owner cannot make multiple reservations for the same date range.
+ The reservation owner can also be a guest.
+ A unique reservation code must be generated for each reservation.
+ Once the reservation is successfully created, a message confirming the reservation should appear on the screen.
+ After the reservation is created, an email containing the reservation information should be sent to the guest's email address. If payment is to be made upon arrival at the hotel, the Reservation Code sent to the email address must be requested from the booker. If the Reservation Code is provided, the reservation must be confirmed.If the Reservation Code is not provided correctly, the email address must be checked and resubmitted. This process cannot be repeated more than three times. The reservation will be cancelled.

**Reservation Information**
+ Check-in Date
+ Check-out Date
+ Adult Count
+ Kid Count
+ Room Count
+ Reservation Date

**Agent Information**
+ First Name
+ Last Name

**Reservation Owner Information**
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
+ Adult Count
+ Children's Ages

### _Reservation Update_: When the “Update” button on the reservation details screen is clicked, the update process begins on the same screen.
If the reservation owner’s country, city, or address information, guest names, or children’s ages need to be changed, the updates can be made directly on this screen.

If the dates need to be changed, the system must first check the availability of the same rooms for the new dates.
For this purpose, an availability check screen should be displayed, showing available rooms based on the saved reservation details.
If the same rooms are available for the new dates, those rooms should be selected, and the update should be completed using the “Update Reservation” button.

If the same rooms are not available, alternative rooms should be shared with the reservation owner for approval.
Once the approved rooms are selected, the reservation should be updated by clicking the “Update Reservation” button.

When the update button is clicked, a new reservation should be created with the new rooms and dates, while the old reservation is canceled.
If the previous reservation was already confirmed, the new reservation should also be automatically set to the confirmed status.
The updated reservation can later be canceled, or if it remains confirmed, it can proceed with check-in.
If the updated reservation is not yet confirmed, it must be confirmed either through payment or by fulfilling the required on-site payment conditions.

During the update process, the Description field is mandatory and must be filled after clicking the “Update Reservation” button.
Once the update process is completed, a new reservation is created, the old one is deleted, and the updated reservation details are sent to the reservation owner via email.
The Reservation Code must remain the same and continue to be used throughout the update process.

**Reservation Changing Information**
+ Reservation Update Date
+ Description

**Reservation Owner**
+ Country
+ City
+ Address

**Guest Information for Each Room**
+ First Name
+ Last Name
+ Children's Ages

### _Reservation Confirmation_: This service allows the confirmation of a reservation by clicking the Confirm Reservation button on the reservation detail screen.
A reservation must be confirmed after the payment has been made or once the reservation is finalized. 

For guests who will make the payment at the hotel, the Reservation Code sent via email must be requested.
If the provided code is correct, the confirmation process is completed. Otherwise, the email address should be verified, and the code should be resent.
This process cannot be repeated more than three times.
If the code remains incorrect, the reservation must be canceled, and during the cancellation process, an explanation must be added indicating that the reservation could not be confirmed.

If the payment is not to be made at the hotel, the reservation should be confirmed after the payment is completed.
To perform the reservation confirmation, the reservation must already be created.
No confirmation should be made in any other reservation status (e.g., if the guest has already checked in or the reservation has been canceled).

If the reservation is not confirmed, no check-in, check-out, or new reservation creation can be performed.
Once the reservation is confirmed, it can be updated, canceled, or checked in.
To confirm the reservation, either agent approval or completion of the payment process is required.

The description field is mandatory and must be at least 30 characters long. Predefined sentences can be used for this purpose (e.g., “Reservation confirmation was provided via email.”, “Reservation confirmation was completed after payment.”).

### _Reservation Cancellation_: This service is used to cancel a previously made reservation. When the Cancel Reservation button is clicked on the reservation detail screen, a form will open to enter a description.
After entering the description, you can complete the process by clicking the Cancel Reservation button, or close the cancellation form by clicking the Close button.
When a cancellation request is made, it is mandatory to provide the reason for the cancellation as a description.
An email notification of the cancellation will be sent to the reservation owner.
For confirmed reservations, the full amount will not be refunded.
Once a reservation is canceled, it cannot be recreated with the same Reservation Code, and no check-in, check-out, or update operations can be performed.

+ If a confirmed reservation is canceled up to one week before the check-in date, 95% of the amount will be refunded.
+ If a confirmed reservation is canceled within one week or less before the check-in date, 80% of the amount will be refunded.
+ If a checked-in guest wishes to cancel their reservation, only half of the remaining amount, excluding the stay days, will be refunded.
+ A cancellation explanation must be provided. After the above checks are completed, the reservation owner will be informed, and the reservation will be canceled once confirmation is received.

### _Reservation Check-in_: This service is used to indicate that a guest has checked in by clicking the "Check-In" button on the reservation detail screen.
For a reservation to be checked in, it must first be confirmed.
If a reservation has already been checked out or canceled, check-in cannot be performed.
If the reservation has been created but not confirmed, it must first be pre-approved, and only then can the check-in process be completed.

+ If the reservation includes multiple rooms, each room should have a radio button in the room details section for selection.
When each responsible adult for a room arrives at the hotel, the corresponding radio button should be checked.
Once all radio buttons are checked, the check-in process is considered complete.

+ If the reservation is not confirmed, these radio buttons should be disabled.

+ The description field during the check-in process is optional.
It can be used if the guest has any special notes or requests to be recorded.

### _Reservation Check-out_: This service is used when a guest is checking out by clicking the "Check-Out" button on the reservation details screen to update the reservation status.
The guest must have already checked in, or if the guest has remaining reserved days but wishes to leave the hotel earlier, the remaining days must first be canceled before performing the check-out process.
In any other case, check-out cannot be completed.
Once check-out is completed, the reservation can no longer be checked in, confirmed, or created again.

+ If the reservation includes multiple rooms and check-in has been completed, all rooms must be vacated during check-out.
For this purpose, after check-in, the radio buttons used for check-in should be replaced with check-out radio buttons, and each should be marked once the room is vacated.
When all radio buttons are selected, the check-out process is considered complete
+ If there is any information that needs to be noted during check-out, it should be entered in the description field.
Using the description field is optional.

### _Room Statuses_: This screen is used by hotel management or authorized personnel to view the current status of all rooms on the present date.
There should be individual tiles or boxes representing each room, and these tiles should be color-coded to indicate the room’s reservation status.
Each tile should display the room number and, if applicable, the guest’s full name for the current day.
If the room is reserved but the guest has not yet checked in, the reservation holder’s name should be displayed instead.

When a user clicks on any room, the system should display that room’s monthly reservation schedule — showing the reservation status for the current and the next 30 days.
This helps hotel management analyze room occupancy patterns and develop marketing strategies or operational action plans accordingly.

### _Room Statuses Report_: From this screen, management should be able to access various statistical reports and data visualizations, including:

+ A. Occupancy & Revenue Analytics
     - Monthly Room Occupancy Rates
     - Seasonal Occupancy Comparison (summer/winter trends)
     - Average Daily Rate (ADR) and Revenue per Available Room (RevPAR)
     - Total Revenue Breakdown (room, restaurant, spa, meeting hall, etc.)
     - Revenue Forecast vs. Actual Comparison

+ B. Guest & Reservation Insights
     - Guest Origin Distribution (by country or city)
     - Reservation Source Breakdown (hotel website, travel agency, phone, OTA, etc.)
     - Guest Type Ratio (individual, group, family, business, agency)
     - New vs. Returning Guests Ratio
     - Booking Lead Time (days between booking and check-in date)

+ C. Time & Behavior-Based Reports
     - Check-in / Check-out Heatmap (time-based activity chart)
     - Length of Stay Distribution
     - Cancellation and No-Show Trends
     - Peak and Low Occupancy Days Visualization

+ D. Financial & Performance Indicators
     - Payment Method Distribution (credit card, cash, online, etc.)
     - Discount Impact on Revenue
     - Cancellation-Related Revenue Loss
     - Monthly Profit Margin Overview

+ E. Operational Efficiency Reports
     - Room Maintenance & Out-of-Service Statistics
     - Housekeeping Workload Distribution
     - Staff Utilization Rate
     - Utility Consumption vs. Occupancy Ratio

+ F. Guest Satisfaction & Feedback Reports
     - Guest Satisfaction Score Over Time
     - Most Common Complaint Categories
     - Service Rating Comparison (cleaning, food, front desk, etc.)
     - Review Platform Ratings (TripAdvisor, Booking.com, Google Reviews)

A “Reporting” or “Analytics” button should open a separate dashboard where these insights are visualized using bar charts, pie charts, heatmaps, and line graphs.
The reporting system should allow time filtering (daily, weekly, monthly, yearly) and exporting data to PDF or Excel formats.