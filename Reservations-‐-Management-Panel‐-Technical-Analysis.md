# Hotel Reservation System APIs

Hotel Reservation System was designed as an application where hotel personnel with different authorities can organize the operation of the hotel and customers who want to come to the hotel can make reservations.

You can access Postman technical analysis [here](https://www.postman.com/filizkh/workspace/hotel-reserve/folder/32358530-3b710e6e-2f40-4053-baf1-c633445ebe36?action=share&source=copy-link&creator=32358530&active-environment=bb2492cd-763e-4cd0-9cb6-33cb00070c76).

## Reservation Service 🛎️

This service includes records of reservations and changes to their status.

### **Reservation**

---

`POST` *findAll*
http://localhost:8087/api/v1/reservations

- This endpoint lists reservations that meet the given conditions.

---

`POST` *findAllAvailibiltyRoom*
http://localhost:8087/api/v1/reservation/available-rooms

- This endpoint lists rooms available between the given dates.

---

`GET` *findReport*
http://localhost:8087/api/v1/reservations/reporting/dashboard

-This endpoint analyzes the booking data and returns a report for sales and marketing.

---

`GET` *findById*
http://localhost:8087/api/v1/reservation/{id}

- This endpoint displays the reservation details of the reservation given its id, the person making the reservation, and the reservation owner.

---

`GET` *findByRoomId*
http://localhost:8087/api/v1/reservation/room/{id}

- This endpoint retrieves the room detail given the room id

---

`GET` *findByReservationIdHistory*
http://localhost:8087/api/v1/reservation/{id}/history

- This endpoint allows viewing all reservation changes given the reservation ID

---

`POST` *create*
http://localhost:8087/api/v1/reservation

- This endpoint allows the creation of a new reservation.

---

`PUT` *update*
http://localhost:8087/api/v1/reservation/{id}

- This allows updating the check-in, check-out and status of the reservation given the endpoint id.

---

`PATCH` *cancel*
http://localhost:8087/api/v1/reservation/cancel/{id}

- This cancels the reservation with the specified endpoint ID. Performs a soft delete. Sets the status to 'CANCELLED'. Kafka also publishes an event. The room becomes available for reservations again.

---

`PATCH` *confirm*
http://localhost:8087/api/v1/reservation/confirm/{id}

- This ensures that the status of the reservation given the endpoint ID is confirmed.

---

`PATCH` *check_in*
http://localhost:8087/api/v1/reservation/check_in/{id}

- This ensures that the status of the reservation given the endpoint ID is check_in.

---

`PATCH` *check_out*
http://localhost:8087/api/v1/reservation/check_out/{id}

- This ensures that the status of the reservation given the endpoint ID is check_out.

---

`PATCH` *check_in*
http://localhost:8087/api/v1/reservation/room/{id}/check_in

-This ensures that the status of the booking room given the endpoint id is check_in.

---

`PATCH` *check_out*
http://localhost:8087/api/v1/reservation/room/{id}/check_out

- This ensures that the status of the booking room given the endpoint id is check_out.

