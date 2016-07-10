#Database Schema

##ER Model
![ER Model](https://github.com/Team-LANS/Lepta/blob/master/Schema/ERModel.png)

##Schema
User (**Name**, Password, Color)  
Bill (**Timestamp**, *User.Name*, Total)  
Item (**Description**, *Bill.Timestamp*, *Bill.Name*, Price)  
Assigned_Item (**Description**, *Bill.Timestamp*, *Bill.Name*, Archived)  
owns (**User.Name**, **Assigned_Item.Description**, **Assigned_Item.Timestamp**, **Assigned_Item.Name**)

##Attribute Description
- ARCHIVED: Boolean
- COLOR: 
- DESCRIPTION: String *(e.g. butter, milk,...)*
- NAME: String
- PASSWORD: 
- PRICE: Double
- TIMESTAMP: 
- TOTAL: Double