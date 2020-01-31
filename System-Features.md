## 1. Overview

* There are 6 main navigations: 
   * [Home](https://github.com/fkvn/pos-system-service-restapi/wiki/System-Features#2-home-tab).
   * [Menu](https://github.com/fkvn/pos-system-service-restapi/wiki/System-Features#3-menu-tab)
   * [Status](https://github.com/fkvn/pos-system-service-restapi/wiki/System-Features#4-status-tab)
   * [Employee](https://github.com/fkvn/pos-system-service-restapi/wiki/System-Features#5-employee-staff-tab)
   * [Inventory](https://github.com/fkvn/pos-system-service-restapi/wiki/System-Features#6-inventory-tab).
   * [Statistic](https://github.com/fkvn/pos-system-service-restapi/wiki/System-Features#7-statistic-tab).

* Available navigations for **Customers**: Menu
* Available navigations for **Staff**: Home, Menu.
* Available navigations for **Admins**: all of them.

* Login/Logout buttons for every page.

> **Notes:**
> * If the feature description declares that the feature allows Admins or Staff only, it should not be available for others. 
> * If the feature doesn't say anything, it means it is available for everyone (in that tab's scope)

## 2. Home Tab 
> **Display all the list of tables in the store.**

Features                  | Description 
------------------------   | -------------
List all tables in the store | Display list of all tables (with table's floor number, name, status, and default image) in the store.
Search | Search for a table by its name, floor number, and status.
Sort-By | Sort the list of tables by their attributes, such as name, floor number, status, time <br>(time the table was starting serve).
Order-By | Display the list of tables with ascending or descending order. 
Add New Table | Allow **Admins** to create a new table
Non-imaging view | Display the list of tables with its name only (non-images).
Clickable on table’s name. | Look at table detail information, including name, date, time, status, estimated order total, cost. <br>Allow **Admins** to edit table’s name as well as delete the table.
Clickable table image | Display [Table view](#21-table-view)
Update table | Allow **Admins** to update table information
Delete table | Allow **Admins** to delete permanently table and its information.


### 2.1 Table view
> **Display list of items in the table’s order.**

Features | Description
--------- | -----------
List all items | Display all items of the current table's order.
Add new item | Add a new item to the current list of items.
Update item's quantity | Update item's quantity from the current list of items.
Remove item | Remove item from the current list of items.
Select Age range | Select age range of the customers.
Print order | Print the list of items from the order.
Print receipt | Print the receipt of the order.
Make payment | Make a payment for the table’s order.

### 3. Menu Tab
> **Display the list of categories and its corresponding items.**

Features | Description
--------- | -----------
List all categories | Display all categories (with its information) of the system.
List all items | Display all items (with its information) of the system.
Search | Search for a category or an item by their name.
Sort-By | Sort the list of categories or items by their attributes, such as name.
Order-By | Ascending or descending
Add a new category | Allow **Admins** to add a new category to the system.
Update a category | Allow **Admins** to update a category's information.
Delete a category | Allow **Admins** to delete a category (all related items will be affected and listed as unknown category)
Add a new item | Allow **Admins** to add a new item to the system.
Assign an item's category | Allow **Admins** to assign/update a category for an item.
Update an item | Allow **Admins** to update an item's information.
Delete an item | Allow **Admins** to delete an item.
Set out-of-stock item | Allow **Admins and Staff** to mark an item is out of stock (if applicable).

### 4. Status Tab

> **Display daily report.**

Features | Description
--------- | -----------
List all available tables | Display all the table name which are available at the moment.
List all working staff | Display all staff name  whose are working so far at that day.
List top-selling items | Display top 5 selling item's name so far at that day.
List out-of-stock item | Display all out-of-stock item's name of the system so far (it could be queried from previous days).
Show daily income | Display the income so far at that day.
Print report | print daily report of all information listed on this tab.

### 5. Employee (Staff) Tab

> **Display employees' information.**

Features | Description
--------- | -----------
List all employees | Display a table with the list employees. Each row of the table includes id, name, employee number (staff id), date of hired.
Search | Search for an employee by name.
Order-By | Ascending or descending.
Clickable employee name | display employee’s detail information (described in the [Data Requirements](https://github.com/fkvn/POS-System-for-Coffee-Shops/blob/master/DataRequirements.md#data-requirements))
Update employee information | Update an employee information
Delete an employee | Delete permanently an employee from the system.
Assign/un-assign admin | Assign/un-assign an employee to be an admin/not admin anymore.

### 6. Inventory Tab

> **Display inventories' information.**

Features | Description
--------- | -----------
List all inventories | Display a table with a list of inventories. Each row of the table includes id, name, status, and type.
Search | Search for an inventory by name.
Sort-By | Sort the inventories by id, name, status, or type.
Order-By | Ascending or descending.
Add new inventory | Add a new inventory to the system.
Clickable inventory name | Display the [iItems view](https://github.com/fkvn/POS-System-for-Coffee-Shops/wiki/System-Functions#61-iitems-view).
Update inventory information | Update an inventory information.
Delete an inventory | Delete an inventory from the system.

### 6.1 iItems View

> **Display iItems' information.**

Features | Description
--------- | -----------
List all iItems | Display a table with a list of iItems related to the selected Inventory. Each row of the table includes id, name, quantity, and unit.
Inventory navigations | Navigate to another inventory's iItems view. For example, you are at the iItems view of "Raw material" inventory. The system should support a shortcut to navigate to the iItems view of "Finished goods" inventory instead of coming back to Inventory Tab and click to the desired inventory.
Search | Search for an iItem by name.
Sort-By | Sort the iItems by id and name.
Order-By | Ascending or descending.
Add a new item | Add a new iItem to the inventory.
Update an iItem information | Update an iItem information.
Delete an iItem | Delete an iItem from an inventory.

### 7. Statistic Tab

> **Display statistic of the store.**

Features | Description
--------- | -----------
List top-selling items (daily / monthly / yearly) | Display top-selling items (up to 6) by graph.
Pick by date | Allow people to pick a date to list the top-selling items.
Pick by month | Allow people to pick a month to list the top-selling items.
Pick by year | Allow people to pick a year to list the top-selling items.
Pick the current day | Shortcut button to list the top-selling items of the current day.


