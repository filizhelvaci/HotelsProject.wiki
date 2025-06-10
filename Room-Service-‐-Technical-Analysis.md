# Hotel Reservation System APIs

Hotel Reservation System was designed as an application where hotel personnel with different authorities can organize the operation of the hotel and customers who want to come to the hotel can make reservations.

## Room Service 🛎️

The service where the room, room type and assets in the rooms are managed.

### **Room**
 
---

`GET` *findSummaryAll*
http://localhost:8083/api/v1/room/summary

- This endpoint displays the id and number of all rooms.

---

`GET` *findById*
http://localhost:8083/api/v1/room/{id}

- Displays the room given this endpoint id.

---

`POST` *findAll*
http://localhost:8083/api/v1/rooms

- This endpoint lists rooms that meet the given conditions.

---

`POST` *create*
http://localhost:8083/api/v1/room

- This endpoint allows creating a new room.

---

`PUT` *update*
http://localhost:8083/api/v1/room/{id}

- This allows updating the information of the room given the endpoint id.

---

`DELETE` *delete*
http://localhost:8083/api/v1/room/{id}

- This deletes the room with the given endpoint id.

---

### **Room Type**

---

`GET` *findSummaryAll*
http://localhost:8083/api/v1/room-types/summary

- This endpoint displays the id and name of all Room Types.

---

`GET` *findById*
http://localhost:8083/api/v1/room-type/{id}

- This end point allows viewing the information of the room type whose id is given.

---

`POST` *findAll*
http://localhost:8083/api/v1/room-types

- This endpoint allows filtering and displaying room types.

---

`POST` *create*
http://localhost:8083/api/v1/room-type

- This endpoint allows creating a new room type.

---

`PUT` *update*
http://localhost:8083/api/v1/room-type/{id}

- This allows the room type information given with the end point id to be updated.

---

`DELETE` *delete*
http://localhost:8083/api/v1/room-type/{id}

- This deletes the room type given the endpoint ID.

---

### **Asset**

---

`GET` *findSummaryAll*
http://localhost:8083/api/v1/assets/summary

- This endpoint displays the id and name of all assets.

---

`GET` *findById*
http://localhost:8083/api/v1/asset/{id}

- This allows the asset whose endpoint id is given to be displayed.

---

`POST` *findAll*
http://localhost:8083/api/v1/assets

- This endpoint lists assets that meet the conditions

---

`POST` *create*
http://localhost:8083/api/v1/asset

- This endpoint enables the creation of new asset.

---

`PUT` *update*
http://localhost:8083/api/v1/asset/{id}

- This allows updating the asset information given the endpoint id.

---

`DELETE` *delete*
http://localhost:8083/api/v1/asset/{id}

- This deletes the asset whose endpoint id is given.

---