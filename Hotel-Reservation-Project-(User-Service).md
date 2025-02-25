# USER SERVICE 
---
## **EMPLOYEE**
+ Stores employee and customer information.
+ Only MANAGER and ADMIN can add employees.

### _Employee findAll_: User information can be listed by authorized personnel
(with filtering)
+ Id
+ E Mail
+ Phone Number
+ First Name
+ Last Name
+ Address
+ Birth Date
+ Gender 
+ Nationality

### _Employee findById_: User information can be viewed by authorized personnel
+ Id

### _Employee Create_: It is created for the new employee by Authorized Personnel.
+ Id
+ IdNumber             
+ E Mail
+ Phone Number
+ First Name
+ Last Name
+ Address
+ Birth Date
+ Gender 
+ Nationality
+ Salary               
+ Position Id          
+ Manager Id           
+ Employment Date             

### _Employee Update_: Updates can be made by authorized personnel
+ E Mail
+ Phone Number
+ First Name
+ Last Name
+ Address
+ Birth Date
+ Gender 
+ Nationality
+ Salary               
+ Position Id          
+ Manager Id
+ Dismissal Date          

### _Employee Delete_: Delete can be made by authorized personnel
+ Id

---

### _Old_Employees findAll_:
+ Id
+ IdNumber             
+ E Mail
+ Phone Number
+ First Name
+ Last Name
+ Address
+ Birth Date
+ Gender 
+ Nationality
+ Salary               
+ Position Id          
+ Manager Id           
+ Employment Date
+ Dismissal Date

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
