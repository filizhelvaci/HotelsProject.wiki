# USER SERVICE 
+ In this service, detailed information of the employees, the units they work in, their starting dates, detailed information of former employees who have left the job, the units they worked in, and the dates they worked and left are kept. The units and positions in the hotel are kept.
---
## **EMPLOYEE**
+ Stores employee information.

### _Employee Listing_: On this screen, employees will be listed with the fields listed below. I should be able to make a list by filtering by the following fields.

 **Filtiring Fields**
+ Last Name
  - Text Search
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
+ Created At
+ Created By
+ Updated At
+ Updated By

**All Job Information**
+ Salary               
+ Position          
+ Department
+ Manager            
+ Start Date
+ End Date

### _Employee Create_: On this screen, personal information and new work experience information about employees are entered and the registration process is done with the same button. However, if a new unit or position is assigned later, another screen should appear where new job information can be added.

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

**New Job Information** 
+ Salary               
+ Position          
+ Department           
+ Start Date          
   
### _Employee Update_: This screen displays the employee's information and this information needs to be updated. Only the salary and manager information of the current experience can be updated in the job information area. If the position and department will change - it should be created from the new job information screen. In other words, if the person's job will change, this process should be done from the new work experience creation screen.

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
                    
### _Employee Delete_: The employee must be deleted. However, the deleted employee information is moved to the former employee list. During this process, the employee's experience is moved to the former employee experience. Additionally, if the employee is a manager of a department, another manager is assigned to that department. After these steps, the employee can be deleted.

### _Employee Experience Create_: When the employee's position or unit changes, it is added as a new experience.

**New Job Information**
+ Salary               
+ Position          
+ Department           
+ Start Date

### _Employee Experience Update_: An update is made when the employee's position or unit is entered incorrectly or needs to be changed.

**Update Job Information**
+ Salary               
+ Position          
+ Department           
+ Start Date

---
## **OLD EMPLOYEE**
+ Stores old employees information.

### _Old Employees Listing_: On this screen, old_employees will be listed with the fields listed below. I should be able to make a list by filtering.

 **Filtiring Fields**
+ Last Name
  - Text Search
+ Position 
  - Multi Selection
+ Department
  - Multi Selection 

 **Display Fields**
+ First Name
+ Last Name
+ E Mail
+ Phone Number         
+ Position          
+ Department           
+ Start Date
+ End Date

### _Old Employee Details_: Detailed information of the old_employee will be displayed on this screen.

**Personal Information**
+ First Name
+ Last Name
+ Identity Number             
+ E Mail
+ Phone Number
+ Address
+ Birth Date
+ Gender 
+ Nationality

**Past Job Information**
+ Salary               
+ Position          
+ Department    
+ Start Date
+ End Date 

---
         
## **POSITION**
+ Each employee must have a Position and a Department affiliated with that position.

### _Position Listing_: On this screen, we should see all the positions and the department in which these positions are in a list.
+ Position Name
+ Department Name
+ Created At
+ Created By
+ Updated At
+ Updated By

### _Position Create_: This service can only be called by authorized personnel.
+ Position Name
+ Department Name

### _Position Update_: This service can only be called by authorized personnel.l
+ Position Name
+ Department Name

---
         
## **DEPARTMENT**
+ There may be more than one position under each department. However, each position should report to only one department.

### _Department Listing_: I should be able to view All Departments on this screen
+ Department Name
+ Department Status
+ Department Manager
+ Created At
+ Created By
+ Updated At
+ Updated By

### _Department Create_: I should be able to add a new department from this screen
+ Department Name
+ Department Manager

### _Department Update_: I should be able to update the department name from this screen.
+ Department Name
+ Department Manager


