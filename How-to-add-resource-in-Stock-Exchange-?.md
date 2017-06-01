# How to add resource in Stock Exchange ?

To start this step you must have read all the documentation, thanks to this I know you can do: Add a task "crontab".

Insert resources in table "resource" or other if adapted : 

![HTASISE](https://i.imgur.com/bNcsWn0.png)

I add the two resources in the "stock_exchange" table with the base price, think of setting the sell value to 100 to start.

![HTASISE](https://i.imgur.com/7Ro9ZuW.png)

To make a new resource (especially 2 new resources I remind you that it works by two), you just have to copy the file: resource1-resource2 (sample) .php rename it as you wish.

Open the file in a text editor.

![HTASISE](https://i.imgur.com/hidg737.png)

Put the id of the resources you want to stock, imaginon that I have a resource called "Frite" with the id 234 in the database (resource_id in the resource table, attention this can be modified according to how you have Adapted) another "Potatoes" with id 245.

I'll put :

`$id_ressource1 = 234;`

`$id_ressource2 = 245;`

I do not change the volatility I like.

Once finished I do a "crontab" task to update it.

Run the PHP script to reset its entered into the stock exchange. You know that you can put a resource on the stock market but without variation just put the same price base in current price, ditto for the price preposent, we do not put PHP treatment and here your resource is in sotck exchange but does not vary, This will avoid quite a problem if you have the same sales system for all resources.
