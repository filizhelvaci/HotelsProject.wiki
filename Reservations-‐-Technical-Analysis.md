# Hotel Reservation System APIs

Hotel Reservation System was designed as an application where hotel personnel with different authorities can organize the operation of the hotel and customers who want to come to the hotel can make reservations.

## Reservation Service 🛎️

This service includes records of reservations and changes to their status.

### **Reservation**
---

`GET` *findById*
http://localhost:8087/api/v1/reservation/{id}

- This endpoint displays the reservation details of the reservation given its id, the person making the reservation, and the reservation owner.

---

`GET` *findAll*
http://localhost:8087/api/v1/reservations

- This endpoint lists reservations that meet the given conditions.

---

`POST` *create*
http://localhost:8087/api/v1/reservation

- This endpoint allows the creation of a new reservation.

---

`GET` *findAllAvailibiltyRoom*
http://localhost:8087/api/v1/reservation/rooms

- This endpoint lists rooms available between the given dates.

---

`PUT` *update*
http://localhost:8087/api/v1/reservation/{id}

- This allows updating the check-in, check-out and status of the reservation given the endpoint id.

---

`DELETE` *delete*
http://localhost:8087/api/v1/reservation/{id}

- This cancels the reservation with the specified endpoint ID. Performs a soft delete. Sets the status to 'CANCELLED'. Kafka also publishes an event. The room becomes available for reservations again..

---

`PUT` *update*
http://localhost:8087/api/v1/reservation/{id}/check_in

- This ensures that the status of the reservation given the endpoint ID is check_in.

---

`PUT` *update*
http://localhost:8087/api/v1/reservation/{id}/check_out

- This ensures that the status of the reservation given the endpoint ID is check_out.
