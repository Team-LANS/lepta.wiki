#ER Model
##Original
The Lepta Database should look like this:  
![ER Model](./res/er/ERModel_ORIGINAL.png)  

##Adaption
In order to be implemented with hibernate and h2, a few changes must be made:
TEST
![ER Model](./res/er/ERModel.png)

#Schema
(**Key**, *Unique*, Normal)  

User (**U_Nr**, *Name*, *Color*, Password)  
Bill (**Nr**, Status, Timestamp, User_Nr)  
Item (**Id**, Description, Price)  
Owner (**User_Nr**, **Item_Id**)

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