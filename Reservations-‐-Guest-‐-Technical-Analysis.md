# Hotel Reservation System APIs

It is a service that allows unregistered guest users to make hotel reservations.

You can access Postman technical analysis [here](https://www.postman.com/filizkh/workspace/hotel-reserve/folder/32358530-58a61053-ee7e-4221-8c92-dd0937ff7e37?action=share&source=copy-link&creator=32358530&active-environment=bb2492cd-763e-4cd0-9cb6-33cb00070c76).

## Reservation Service 🛎️

This service includes records of reservations and changes to their status.

### **Reservation**

---

`POST` *findAllAvailibiltyRoom*
http://localhost:8087/api/v1/guest/available-rooms

- This endpoint lists rooms available between the given dates.

---

`POST` *findReservationSummary*
http://localhost:8087/api/v1/guest/reservation/payment/summary/search

- This endpoint will update the booking summary with each room selection.

---

`GET` *findByRoomId*
http://localhost:8087/api/v1/guest/room/{id}

- This endpoint retrieves the room detail given the room

---

`POST` *findReservationPaymentDetail*
http://localhost:8087/api/v1/guest/reservation/payment/detail/search

- This endpoint is the screen where payment details are displayed according to the selected rooms and given days.

---

`POST` *create*
http://localhost:8087/api/v1/guest/reservation

- This endpoint allows the creation of a new reservation.

---

`PATCH` *confirm*
http://localhost:8087/api/v1/guest/verification/confirm/{id}

- This ensures that the status of the reservation given the endpoint ID is confirmed.

---

`PATCH` *resend*
http://localhost:8087/api/v1/guest/resend/{id}

- This ensures that a confirmation code is sent again for the reservation given the endpoint ID.

