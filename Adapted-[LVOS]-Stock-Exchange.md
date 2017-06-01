As with most of my resources, the resource needs to be more or less adapted to your existing systems.


### For [LVOS] Inventory System (Not yet available, Soon ?)

Already integrated 😃 

### For vdk_inventory (procedurally) ([Link GitHub](https://github.com/vodkhard/vdk_inventory))

1. Delete ____'resource'____ table SQL or do not install it you will not need it !
2. Replace `ALTER TABLE 'stock_exchange' ADD CONSTRAINT 'fk_resource_id' FOREIGN KEY ('resource_id') REFERENCES 'resources' ('resources_id');` to `ALTER TABLE 'stock_exchange' ADD CONSTRAINT 'fk_resource_id' FOREIGN KEY ('resource_id') REFERENCES 'items' ('id');` on _stock_exchange.sql_
3. Add to event item:sell from server_script : At the beginning of the event : `local price = whereIsPriceR(id,nil)` Add or replace : `user:addMoney(tonumber(price))` Add end of the event : `addSell(id)`
4. Surely put a notification system indicating the price of the sale ? Up to you
5. Greeat !



 
