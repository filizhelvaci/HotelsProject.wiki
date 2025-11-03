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

- There should be a Special Requests section next to the area where the number of rooms and guests are displayed. Clicking this should open a form. In this form, users can select requests such as: - Rooms should be adjacent to each other, - Rooms should be on the same floor, - Rooms should have a desk, - Rooms should have a private safe, - Rooms should have a smart TV. Once the selection is complete, click OK and close the form.

**Room Selection Action for Reservations**

- Next to the fields for dates, number of rooms, and number of guests, there should be a "Check Rooms and Prices" button.
Clicking this button should take you to another screen, where you should see buttons representing the number of rooms selected. Click the button for the room you want to select. The list should be filtered based on the number of adults and children you provide, as well as any special requests, and the available rooms should be listed.
- The first room button should be selected by default. The rooms that meet the desired features for this room should be listed.
- Each listed room should display its price, occupancy, room type, and reservation button.

**Viewing Details of Rooms Listed for Reservation**

- Clicking the room details button below the room you want to view details of should open a screen displaying the room's details.
- This screen should display information such as the room's features (assets), the number of guests staying, the room size, the room services provided, and the room's price.
- The room details window should include a reservation button. After viewing the details, you can make a reservation. If you don't want to make a reservation and instead view another room, you can close the screen by clicking the close button.If you've added more than one room, you must select the room from the other room(s).

**Reservation summary screen**

- After selecting all rooms, the information for the rooms to be reserved should appear on the right side of the screen. The total price including room charges and tax should be displayed in this area.
- When you click the buttons that display the number of rooms you wish to reserve, a list of rooms matching your reservation requests will appear until you click the "Confirm Reservation" button, allowing for room swaps if desired. The summary screen on the right side of the screen, including summaries of selected rooms and total prices, should be updated with each selection.

**Reservation Completion Action**
- Clicking the "Complete Reservation" button opens the reservation creation screen. This screen allows you to enter the name and surname of the adult responsible for each room. The name and surname fields cannot contain numbers or special characters. Spaces are accepted. Latin alphabets must begin and end with a letter. Punctuation marks such as "-", ", ", ". ", "'", "slashes, commas, periods, and dashes are accepted. Multiple consecutive punctuation marks and multiple spaces are not accepted. However, spaces are accepted before and after punctuation marks.For each room to be reserved, both fields (Name and Surname) must be entered.
- After entering the necessary information for the room, the name, surname, email address and telephone number of the person making the reservation must be entered.
- After entering the necessary information for the room, the name, surname, email address and phone number of the person making the reservation, as well as country, city and address information must be entered. 
- The email address must be an e-mail address.
- Make sure that the phone number is entered as a phone number that complies with international standards. 
- The country must be selected from the drop-down list. 
- The city must be selected from the drop-down list. 
- The address must be at least 10 and at most 250 characters. Special characters cannot be used except for the following characters, which include International Latin Characters and are frequently used in addresses: period, comma, slash "/", dash "-", backslash "\", parentheses "( )", hash "#", apostrophe "' ", colon ": ", double quotes ( " ), ampersand "&", numbers, spaces. Any other repeating spaces, or special characters. It must also consist of at least 3 words.
- To allow card payment, a "Get a 10% discount on card payments" button should be provided. Payment should be made by card here. If the booker doesn't click this, payment will be made at the hotel entrance. 
- When they click the "Complete Reservation" button, an email should be sent to the booker, including the reservation details and a 6-digit verification code. A screen should appear prompting them to enter the verification code. The booker must enter the verification code they receive in their email within 2 minutes. If they don't enter it or enter it incorrectly, there should be a "Resend" option. Once the verification code is entered correctly, the reservation is confirmed. The final reservation information should be sent to the booker via email.