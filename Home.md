Welcome to the Team2 wiki!


## PizzaDBManager
The PizzaDBManager provides (static) methods for interacting with the database for other classes to call. As a result, other classes do not need to be concerned with forming proper SQL syntax in every operation. The methods provided by the PizzaDBManager return either the specific piece of info requested or a PizzaDBEntity which contains many pieces of info relating to the object. EX: A pizza entity would contain the sauce and crust option entities along with other info like price.

## PizzaDBEntity
The objects created as instances of PizzaDBEntity represent data stored in the database. This abstraction makes handling the data much simpler and concise. One thing to note is that PizzaDBEntity objects do not reflect the info in the database at all times; instead it reflects the info in the database at the time the data was accessed. EX: If I retrieve a pizza from the database as a Pizza object and then update that pizza in the database, the Pizza object will see no change and will still hold its former information.