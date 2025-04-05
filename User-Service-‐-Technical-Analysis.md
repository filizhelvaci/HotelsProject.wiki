# Hotel Reservation System APIs

Hotel Reservation System was designed as an application where hotel personnel with different authorities can organize the operation of the hotel and customers who want to come to the hotel can make reservations.

## User Service :bellhop_bell:

This service includes personal information of hotel employees, their work experience in the hotel, positions and departments.

### **Employee**
 
---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findSummaryAll*
http://localhost:8085/api/v1/employees/summary

- This endpoint displays the id and number of all employee.

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findById*
http://localhost:8085/api/v1/employee/{id}

- This endpoint displays the personal information and work experiences of the employee given the identity.

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findAll*
http://localhost:8085/api/v1/employees

- This endpoint lists employees that meet the given conditions.

---

$\textsf{\color[rgb]{0.0, 1.0, 1.0}POST}$ *create*
http://localhost:8085/api/v1/employee

- This endpoint allows creating a new employee with current experience.

---

$\textsf{\color[rgb]{1.0, 1.0, 0.0}PUT}$ *update*
http://localhost:8085/api/v1/employee/{id}

- This allows updating the employee's personal information and current work experience, salary and supervisor, given the endpoint ID.

---

$\textsf{\color[rgb]{1.0, 0.0, 0.0}DELETE}$ *delete*
http://localhost:8085/api/v1/employee/{id}

- This deletes the employee with the given endpoint id.

---

### **Employee Old**

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findById*
http://localhost:8085/api/v1/employee-old/{id}

- This end point allows viewing the information of the old employee whose id is given.

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findAll*
http://localhost:8085/api/v1/employees-old

- This endpoint allows filtering and displaying employees old.

---

### **Employee Experience**

---

$\textsf{\color[rgb]{0.0, 1.0, 1.0}POST}$ *create*
http://localhost:8085/api/v1/employee/{id}/experience

- This endpoint enables the creation of new employee experience.

---

### **Department**

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findSummaryAll*
http://localhost:8085/api/v1/departments/summary

- This endpoint displays the id and name of that ACTIVE departments.

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findAll*
http://localhost:8085/api/v1/departments

- This endpoint lists departments that ACTIVE

---

$\textsf{\color[rgb]{0.0, 1.0, 1.0}POST}$ *create*
http://localhost:8085/api/v1/department

- This endpoint enables the creation of new department.

---

$\textsf{\color[rgb]{1.0, 1.0, 0.0}PUT}$ *update*
http://localhost:8085/api/v1/department/{id}

- This allows updating the department information given the endpoint id.

---

$\textsf{\color[rgb]{1.0, 0.0, 0.0}DELETE}$ *delete*
http://localhost:8085/api/v1/department/{id}

- This deletes the department with the given endpoint id.

---

### **Position**

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findSummaryAll*
http://localhost:8085/api/v1/positions/summary

- This endpoint displays the id and name of that ACTIVE positions.

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findAll*
http://localhost:8085/api/v1/positions

- This endpoint lists positions that ACTIVE

---

$\textsf{\color[rgb]{0.0, 1.0, 1.0}POST}$ *create*
http://localhost:8085/api/v1/position

- This endpoint enables the creation of new position.

---

$\textsf{\color[rgb]{1.0, 1.0, 0.0}PUT}$ *update*
http://localhost:8085/api/v1/position/{id}

- This allows updating the position information given the endpoint id.

---

$\textsf{\color[rgb]{1.0, 0.0, 0.0}DELETE}$ *delete*
http://localhost:8085/api/v1/position/{id}

- This deletes the position with the given endpoint id.

---