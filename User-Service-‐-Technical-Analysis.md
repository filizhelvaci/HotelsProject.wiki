# Hotel Reservation System APIs

Hotel Reservation System was designed as an application where hotel personnel with different authorities can organize the operation of the hotel and customers who want to come to the hotel can make reservations.

## User Service 🛎️

This service includes personal information of hotel employees, their work experience in the hotel, positions and departments.

### **Employee**
---

`GET` *findSummaryAll*
http://localhost:8085/api/v1/employees/summary

- This endpoint displays the id and number of all employee.

---

`GET` *findById*
http://localhost:8085/api/v1/employee/{id}

- This endpoint displays the personal information and work experiences of the employee given the identity.

---

`GET` *findAll*
http://localhost:8085/api/v1/employees

- This endpoint lists employees that meet the given conditions.

---

`POST` *create*
http://localhost:8085/api/v1/employee

- This endpoint allows creating a new employee with current experience.

---

`PUT` *update*
http://localhost:8085/api/v1/employee/{id}

- This allows updating the employee's personal information and current work experience, salary and supervisor, given the endpoint ID.

---

`DELETE` *delete*
http://localhost:8085/api/v1/employee/{id}

- This deletes the employee with the given endpoint id.

---

### **Employee Old**

---

`GET` *findById*
http://localhost:8085/api/v1/employee-old/{id}

- This end point allows viewing the information of the old employee whose id is given.

---

`GET` *findAll*
http://localhost:8085/api/v1/employees-old

- This endpoint allows filtering and displaying employees old.

---

### **Employee Experience**

---

`POST` *create*
http://localhost:8085/api/v1/employee/{id}/experience

- This endpoint enables the creation of new employee experience.

---

`PUT` *update*
http://localhost:8085/api/v1/employee/{id}/experience

- This endpoint ensures the new employee experience is updated.

---

### **Department**

---

`GET` *findSummaryAll*
http://localhost:8085/api/v1/departments/summary

- This endpoint displays the id and name of that ACTIVE departments.

---

`GET` *findAll*
http://localhost:8085/api/v1/departments

- This endpoint lists departments that ACTIVE

---

`POST` *create*
http://localhost:8085/api/v1/department

- This endpoint enables the creation of new department.

---

`PUT` *update*
http://localhost:8085/api/v1/department/{id}

- This allows updating the department information given the endpoint id.

---

`DELETE` *delete*
http://localhost:8085/api/v1/department/{id}

- This deletes the department with the given endpoint id.

---

### **Position**

---

`GET` *findSummaryAll*
http://localhost:8085/api/v1/positions/summary

- This endpoint displays the id and name of that ACTIVE positions.

---

`GET` *findAll*
http://localhost:8085/api/v1/positions

- This endpoint lists positions that ACTIVE

---

`POST` *create*
http://localhost:8085/api/v1/position

- This endpoint enables the creation of new position.

---

`PUT` *update*
http://localhost:8085/api/v1/position/{id}

- This allows updating the position information given the endpoint id.

---

`DELETE` *delete*
http://localhost:8085/api/v1/position/{id}

- This deletes the position with the given endpoint id.

---