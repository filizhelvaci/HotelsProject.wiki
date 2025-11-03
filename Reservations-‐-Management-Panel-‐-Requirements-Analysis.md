### _Reservation Listing_: On this screen, reservations will be listed using the fields listed below. I also need to be able to filter reservations using the filter fields provided below. Displaying the reservation status in the reservation list is necessary for staff to track reservations.

**Display Fields**
+ Representative (First Name + Last Name)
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
+ Booker Last Name : 
  Text Search
  Search must be at least 1 character and at most 20 characters.
  Filtering cannot be done with numbers and special characters, or any special characters other than periods, commas, dashes, and apostrophes. Searches can be made between letters and spaces. Searches cannot be made with multiple consecutive punctuation marks. Spaces can be used before or after the permitted punctuation marks.
+ Reservation Status :
  Multiple Selection
  Multiple selections must be made from the drop-down list.
+ Room Number :
  Multiple Selection
  Multiple selections must be made from the drop-down list. Direct room numbers must also be allowed.
+ Representative :
  Text Search
  Searches must be made with a minimum of 1 character and a maximum of 20 characters.
  No numbers or special characters, other than periods, commas, dashes, and apostrophes, can be used in filtering. Searches can be made between letters and spaces. Searches cannot be made with multiple consecutive punctuation marks. Spaces can be used before or after the permitted punctuation marks.
+ Check-in Date :
  Must be a date selection from the calendar.
  If only the check-in date is selected, only reservations scheduled for check-in on that day should be displayed.
+ Check-out Date :
  Must be a date selection from the calendar.
  If only the check-out date is selected, only reservations scheduled for check-out on that date should be displayed.
  If both check-in and check-out dates are selected, only reservations matching the two dates should be listed.