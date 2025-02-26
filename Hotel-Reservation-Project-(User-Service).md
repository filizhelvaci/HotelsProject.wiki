# USER SERVICE 
+ In this service, detailed information of the employees, the units they work in, their starting dates, detailed information of former employees who have left the job, the units they worked in, and the dates they worked and left are kept. The units and positions in the hotel are kept.
---
## **EMPLOYEE**
+ Stores employee information.

### _Employee Listing_: On this screen, employees will be listed with the fields listed below. I should be able to make a list by filtering from these fields according to Surname, Date of Birth, Position and unit of employment.

+ First Name
+ Last Name
+ E Mail
+ Phone Number
+ Birth Date
+ Gender 
+ Position
+ Department

### _Employee Details_: Detailed information of the employee will be displayed on this screen.

+ First Name
+ Last Name
+ Identity Number             
+ E Mail
+ Phone Number
+ Address
+ Birth Date
+ Gender 
+ Nationality
+ Salary               
+ Position          
+ Department
+ Responsible Supervisor            
+ Start Date

### _Employee Create_: On this screen, the following information about employees is entered into the system.

+ First Name
+ Last Name
+ Identity Number             
+ E Mail
+ Phone Number
+ Address
+ Birth Date
+ Gender 
+ Nationality
+ Salary               
+ Position          
+ Manager
+ Department           
+ Start Date             

### _Employee UpdateById_: On this screen, the details of the employee whose ID is given are displayed and this information must be updated.

+ First Name
+ Last Name
+ Identity Number             
+ E Mail
+ Phone Number
+ Address
+ Birth Date
+ Gender 
+ Nationality
+ Salary               
+ Position          
+ Manager
+ Department           
+ Start Date                      

### _Employee DeleteById_: The employee whose ID is given should be deleted. However, the deleted employee's information should be stored elsewhere

---
## **OLD_EMPLOYEE**
+ Stores old_employees information.

### _Old_Employees Listing_:

+ First Name
+ Last Name
+ Identity Number             
+ E Mail
+ Phone Number
+ Address
+ Birth Date
+ Gender 
+ Nationality
+ Salary               
+ Position          
+ Manager
+ Department           
+ Start Date
+ End Date


---
         
## **POSITION**

### _Position findAll_: Management of room type assets from the administrator (staff) panel
+ Id
+ Position Name

### _Position Create_: This service can only be called by authorized personnel.
+ Id
+ Position Name

### _Position Update_: This service can only be called by authorized personnel.l
+ Id
+ Position Name

### _Position Delete_: This service can only be called by authorized personnel.
+ Id
