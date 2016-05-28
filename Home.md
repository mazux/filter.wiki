# Ajax Filter 




<br>
> Ajax Filtering of search results, by selecting the main categories from a left list, which contains unique values of all data in a specific table in DATABASE.

 

<br><br><br>
`Database class` with the `global` variable `$db` is to connect to the database:
 
   `__construct()` function: to establish the connection with the database.
 
   `set_query($query)` function: to execute the `$query` via established connection and retrieve the data from the database as an associative array.
 
   `get_data()` function: to retrieve all data from the targeting table.

<br><br><br>

``Filter Class``

`get_attribute_values()` function: to get all the rows from the specific table `products` and return it as an associative array.

`get_attribute_unique_values()` function: to remove all repeated values from the result of `get_attribute_values()`.

<br><br><br>
