![MR](https://i.imgur.com/f1NuPys.png)

***

The tables are the one that I use it are not necessarily adapted to your server so it will be necessary to delete, edit or to add fields or tables according to the needs.

### **Table : resources**

* **resource_id** = The ID of the resource, it is auto_increment
* **resource_name** = Name of resource
* _resource_weight_ = Not useful for this resource, useful in my inventory system. Can therefore be deleted.
* _resource_type_ = Not useful for this resource, useful in my inventory system. Can therefore be deleted.
* _resource_type_libelle_ = Not useful for this resource, useful in my inventory system. Can therefore be deleted.
* _resource_value_ = Not useful for this resource, useful in my inventory system. Can therefore be deleted.

### **Table : stock_exchange**

* **resource_id** = ID of the resource, foreign key reference resource_id from table resources. It is therefore necessary to put the ID of the resource that we wish to put on the stock exchange
* **price_current** = Current price on the stock exchange
* **price_previous** = What was there before the price update
* **price_base** = Departure price without crowds
* **coef** = The coefficient is the maximum or minimum % for which a resource can move. For example: the price of a resource is $ 100 with a coef of 50, it will not be able to go below $ 50 and above $ 150.
* **sell** = Number of resources sold

