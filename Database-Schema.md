#ER Model
##Original
The Lepta Database should look like this:  
![ER Model](./res/er/ERModel_ORIGINAL.png)  

##Adaption
In order to be implemented with hibernate and h2, a few changes must be made:
![ER Model](./res/er/ERModel.png)

#Schema
(**Key**, *Unique*, Normal)  

User (**User_Id**, *User_Name*, *Color*, Password)  
Bill (**Bill_Id**, Bill_Name, Status, Timestamp, User_Id)  
Item (**Item_Id**, Description, Price)  
Owner (**User_Id**, **Item_Id**)

#Attributes
- COLOR: Enum
- DESCRIPTION: String
- ID: Integer
- NAME: String
- NR: Integer
- PASSWORD: 
- PRICE: Double
- STATUS: Enum, *new, assigned* or *archived*
- TIMESTAMP: 
- USER_NR: Integer