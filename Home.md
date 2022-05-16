Welcome to the Team2 wiki!


## PizzaDBManager
The PizzaDBManager provides (static) methods for interacting with the database for other classes to call. As a result, other classes do not need to be concerned with forming proper SQL syntax in every operation. The methods provided by the PizzaDBManager return either the specific piece of info requested or a PizzaDBEntity which contains many pieces of info relating to the object. EX: A pizza entity would contain the sauce and crust option entities along with other info like price.

## PizzaDBEntity
The objects created as instances of PizzaDBEntity represent data stored in the database. This abstraction makes handling the data much simpler and concise. One thing to note is that PizzaDBEntity objects do not reflect the info in the database at all times; instead it reflects the info in the database at the time the data was accessed. EX: If I retrieve a pizza from the database as a Pizza object and then update that pizza in the database, the Pizza object will see no change and will still hold its former information.

## DuesPizzaApplication
This is the main program for this application, it is the class that runs the program. It creates the database, menu bar, and stage. For cleaner code, instead of having all the scenes in one program, they were put into their classes. DuesPizzaApplication takes those classes and adds them to the primary stage to display them.

## Help
This class creates the help scene, which stores the purpose of the program and how to order a pizza. 

## InsertCustomerScene
This scene creates the customer ID needed to order a pizza. It requires the user's name, address, and phone number to be entered for it to give a customer ID. 

## InsertPizzaScene
This scene is where the pizzas are ordered, it takes a customer ID, the pizzas size, crust, sauce, and toppings. Customer ID is pre-loaded if the user created a customer ID, or it can be manually entered. The customer ID, size, crust, and sauce are all mandatory but toppings are optional and multiple can be selected.

## FinalCost
This scene is where the customers CID, name, and total cost are shown in a list. When clicked, they provide all the orders of the customer with all the information about the orders, including price.
