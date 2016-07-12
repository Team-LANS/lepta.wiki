#ER Model
![ER Model](./res/ERModel.png)

#Schema
User (**Name**, Color, Password)  
Bill (**Nr**, Status, Timestamp, User.Name)  
Item (**Id**, *Bill.Nr*, Description, Price)  
owns (**User.Name**, **Item.Nr**, **Item.Id**)

#Attributes
- COLOR: 
- DESCRIPTION: String
- ID: Integer
- NAME: String
- NR: Integer
- PASSWORD: 
- PRICE: Double
- STATUS: *new, assigned* or *archived*
- TIMESTAMP: 