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

- Displays the employee given this endpoint id.

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findAll*
http://localhost:8085/api/v1/employees

- This endpoint lists employees that meet the given conditions.

---

$\textsf{\color[rgb]{0.0, 1.0, 1.0}POST}$ *create*
http://localhost:8085/api/v1/employee

- This endpoint allows creating a new employee.

---

$\textsf{\color[rgb]{1.0, 1.0, 0.0}PUT}$ *update*
http://localhost:8085/api/v1/employee/{id}

- This allows updating the information of the employee given the endpoint id.

---

$\textsf{\color[rgb]{1.0, 0.0, 0.0}DELETE}$ *delete*
http://localhost:8085/api/v1/employee/{id}

- This deletes the employee with the given endpoint id.

---

### **Employee_Old**

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findSummaryAll*
http://localhost:8085/api/v1/employees-old/summary

- This endpoint displays the id and name of all old employees.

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

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findSummaryAll*
http://localhost:8085/api/v1/employee/experience/summary

- This endpoint displays the id and name of all employee experience.

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findById*
http://localhost:8085/api/v1/employee/{emp-id}/experience/

- This allows viewing of the entire work experience of an employee given the endpoint employee id.

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findAll*
http://localhost:8085/api/v1/employee/experiences

- This endpoint lists employee experiences that meet the conditions

---

$\textsf{\color[rgb]{0.0, 1.0, 1.0}POST}$ *create*
http://localhost:8085/api/v1/employee/experience

- This endpoint enables the creation of new employee experience.

---

$\textsf{\color[rgb]{1.0, 1.0, 0.0}PUT}$ *update*
http://localhost:8085/api/v1/employee/{emp-id}/experience/{exp-id}

- This allows updating the employee experience information given the endpoint employee-id and experience-id.

---

$\textsf{\color[rgb]{1.0, 0.0, 0.0}DELETE}$ *delete*
http://localhost:8085/api/v1/employee/{emp-id}/experience

- This deletes the last employee experience for the employee given the endpoint employee id.

---

### **Employee Old Experience**

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findSummaryAll*
http://localhost:8085/api/v1/employee-old/experience/summary

- This endpoint displays the id and name of all old employee experience.

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findById*
http://localhost:8085/api/v1/employee-old/{emp-id}/experience/

- This allows viewing of the entire work experience of an employee given the endpoint employee id.

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findAll*
http://localhost:8085/api/v1/employee-old/experiences

- This endpoint lists employee experiences that meet the conditions

---

### **Department**

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findSummaryAll*
http://localhost:8085/api/v1/departments/summary

- This endpoint displays the id and name of all departments.

---

$\textsf{\color[rgb]{0.0, 1.0, 1.0}POST}$ *findAll*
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

### **Position**

---

$\textsf{\color[rgb]{0.0, 1.0, 0.0}GET}$ *findSummaryAll*
http://localhost:8085/api/v1/positions/summary

- This endpoint displays the id and name of all positions.

---

$\textsf{\color[rgb]{0.0, 1.0, 1.0}POST}$ *findAll*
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