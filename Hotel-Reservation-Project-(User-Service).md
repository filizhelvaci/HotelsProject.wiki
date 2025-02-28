# USER SERVICE 
+ In this service, detailed information of the employees, the units they work in, their starting dates, detailed information of former employees who have left the job, the units they worked in, and the dates they worked and left are kept. The units and positions in the hotel are kept.
---
## **EMPLOYEE**
+ Stores employee information.

### _Employee Listing_: On this screen, employees will be listed with the fields listed below. I should be able to make a list by filtering by the following fields.

 **Filtiring Fields**
+ Last Name
  - Text Search
+ Birth Date
  - Single Selection (As Years It can be None )
  - Single Selection (As Months It can be None)
+ Position 
  - Multi Selection
+ Department
  - Multi Selection 

 **Display Fields**
+ First Name
+ Last Name
+ E Mail
+ Phone Number
+ Birth Date
+ Gender 
+ Position
+ Department

### _Employee Details_: Detailed information of the employee will be displayed on this screen.

**Personel Information**
+ First Name
+ Last Name
+ Identity Number             
+ E Mail
+ Phone Number
+ Address
+ Birth Date
+ Gender 
+ Nationality

**Current Job Information**
+ Salary               
+ Position          
+ Department
+ Supervisor            
+ Start Date

**Past Job Information
+ Salary               
+ Position          
+ Department
+ Supervisor            
+ Start Date
+ Transition Date

### _Employee Create_: On this screen, the following information about employees is entered into the system.Every employee should have a position and every position should have a department to which it reports.

**Personel Information**
+ First Name
+ Last Name
+ Identity Number             
+ E Mail
+ Phone Number
+ Address
+ Birth Date
+ Gender 
+ Nationality

**Current Job Information**
+ Salary               
+ Position          
+ Department
+ Supervisor           
+ Start Date             

### _Employee Update_: On this screen, the employee's information is displayed and this information needs to be updated.

**Personel Information**
+ First Name
+ Last Name
+ Identity Number             
+ E Mail
+ Phone Number
+ Address
+ Birth Date
+ Gender 
+ Nationality      

**Current Job Information** (When job information is wanted to be updated, the last job information should be added to the past job information.)        
+ Salary
+ Position          
+ Department
+ Supervisor           
+ Start Date                     

### _Employee DeleteById_: The employee whose ID is given should be deleted. However, the deleted employee's information should be stored elsewhere

---
## **OLD_EMPLOYEE**
+ Stores old_employees information.

### _Old_Employees Listing_: On this screen, old_employees will be listed with the fields listed below. I should be able to make a list by filtering from these fields according to Surname, End Date between, Position and Department.

+ First Name
+ Last Name
+ E Mail
+ Phone Number             
+ Last Position          
+ Last Supervisor
+ Last Department           
+ Start Date
+ End Date

### _Old_Employee Details_: Detailed information of the old_employee will be displayed on this screen.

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
+ Last Position          
+ Last Department
+ Last Supervisor            
+ Start Date
+ End Date
+ Created Date (Date the employee was deleted)
+ Created By (Person who deleted the employee)

---
         
## **POSITION**
+ Each employee must have a Position and a Department affiliated with that position.

### _Position Listing_: On this screen, we should see all the positions and the department in which these positions are in a list.
+ Id
+ Position Name
+ Department Name

### _Position Create_: This service can only be called by authorized personnel.
+ Id
+ Position Name
+ Department Name
+ Created Date
+ Created By

### _Position Update_: This service can only be called by authorized personnel.l
+ Id
+ Position Name
+ Department Name
+ Updated Date
+ Updated By

### _Position DeleteById_: This service can only be called by authorized personnel.

---
         
## **DEPARTMENT**
+ There may be more than one position under each department. However, each position should report to only one department.

### _Department Listing_: I should be able to view All Departments on this screen
+ Id
+ Department Name

### _Department Details_: I should be able to view Details of Department on this screen
+ Id
+ Department Name
+ Positions

### _Department Create_: I should be able to add a new department from this screen
+ Id
+ Department Name
+ Created Date
+ Created By

### _Department Update_: I should be able to update the department name from this screen.
+ Id
+ Department Name
+ Updated Date
+ Updated By

### _Department DeleteById_: I should be able to delete the department from this screen

