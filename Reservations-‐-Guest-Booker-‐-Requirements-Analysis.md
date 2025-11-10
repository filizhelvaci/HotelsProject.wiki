## Reservation Home Page
When a guest booker wants to make a reservation, the hotel's home page opens.
This page contains photos of the hotel and contact information.
This page should display the check-in and check-out dates for the reservation.

**Reservation Date Selection Action**
- In this field, the Check-in field should default to the day after the current date. The Check-out field should default to two days after the current date.
- When you click this field, a calendar should appear for selecting dates, and the default dates should be marked. Past dates should be disabled on the calendar. Select the desired dates from the calendar and click OK. Then close the calendar. The check-in date on the calendar should not be later than the check-out date. This control should be implemented on the calendar.

**Specifying the Number of Rooms and Entering the Number of Guests for a Reservation**

- On the home page, next to the field displaying the reservation date, there should be a field displaying the total number of rooms and the total number of guests staying. Clicking this field should open a form. By default, 1 room should be selected. A maximum of 9 rooms can be added to a reservation. A total of 10 rooms can be reserved.
- Next to the "Add Room" field, there should be a field for selecting the number of adults. This field should be a maximum of 10. The default number should be 1.
- And a maximum of 9 rooms can be added to a reservation. A total of 10 rooms can be reserved.
- Next to the "Adult" field, there should be a field for selecting the number of children. This field should be 0 by default, and the maximum number of children per room should be 5. The total number of adults and children should not exceed 15.
- Each time the number of children is increased, there should be a drop-down list for selecting the child's age. Selections can be made up to a maximum of 17 years of age.
- When you click the "Add Room" button, fields for selecting the number of adults and children should appear next to it.
Once you've added rooms and entered the number of guests, click the "OK" button and close the screen.
- The total number of selected rooms and the total number of guests should appear in the fields on the main screen.

**Special Requests Action for Reservations**

- There should be a Special Requests section next to the area where the number of rooms and guests are displayed. Clicking this should open a form. In this form, users can select requests such as:- Rooms should be on the same floor, click OK and close the form.

**Room Selection Action for Reservations**

- Next to the fields for dates, number of rooms, and number of guests, there should be a "Check Rooms and Prices" button.

Clicking this button will take you to another screen where you'll see buttons indicating the number of rooms you've selected. Click the button for the room you want to select. The list should be filtered based on the number of adults and children you specified, as well as any special requests, and only available rooms should be listed.

- The first room button should be selected by default. Rooms with the desired features for this room should be listed.
- The following information is displayed above each listed room:

**Display Field(For Each Room)**
- Price
- Room Type
- Room Details button
- Select Room button

**Viewing Details of Rooms Listed for Reservation**

- Clicking the room details button below the room you want to view details of should open a screen displaying the room's details.
- This screen should display information such as the room's features (assets), the number of guests staying, the room size, the room services provided, and the room's price.
- The room details window should include a reservation button. After viewing the details, you can make a reservation. If you don't want to make a reservation and instead view another room, you can close the screen by clicking the close button.If you've added more than one room, you must select the room from the other room(s).

**Room Details**
**Display Fields**
- Price
- Room Type Name
- Room Type Description
- Room Size (m²)
- Number of Guests Occupying the Room
- Room Assets

After selecting the number of rooms to reserve, the reservation automatically proceeds to the Reservation Completion screen.

**Reservation Summary Screen**

- After each room is selected, the information for the reserved rooms should appear on the right side of the screen. The total price, including room charges and taxes, should be displayed in this area. The name of each room, the number of occupants for the room, and the price information should be present in this section.

- If there is more than one room, the prices and information should be updated with every change in the room selection.

- This summary screen should also include the total room charge, the tax charge, and the grand total price. At the bottom, there should be a "Continue Reservation" button.

**Guest Information Entry Process for Reservations**
- When you click the "Continue to Reservation" button, the reservation creation screen will open. On this screen, you can enter the first and last names of the adult responsible for each room. Each field must contain a minimum of 2 and a maximum of 50 characters. Both fields (First and Last Name) must be entered for each room to be booked.
- After entering the required room information, the first and last name of the person making the reservation must be entered, along with the country, city, and address.
- The email address must be in the same email address format.
- Ensure the phone number is entered in accordance with international standards.
- The country must be selected from the drop-down list.
- The city must be selected from the drop-down list.
- The address must be at least 10 and at most 250 characters. It must also be at least 3 words. - When you click the "Create Reservation" button, an email containing the reservation information and a 6-digit verification code will be sent to the person making the reservation. A screen will appear asking the person making the reservation to enter the verification code sent to their email address. The person making the reservation must enter the verification code within 2 minutes. If it is not entered or entered incorrectly, there will be an option to "Resend." The reservation will be confirmed once the verification code is entered correctly. The exact reservation information must be emailed to the person making the reservation.

**Reservation Information**
+ Check-in Date
+ Check-out Date
+ Adult Count
+ Kid Count
+ Room Count

**Reservation Owner Information**
+ First Name
+ Last Name
+ Phone Number
+ Email
+ Country
+ City
+ Address

**Guest Information for Each Room**
+ First Name
+ Last Name
+ Adult Count
+ Children's Ages