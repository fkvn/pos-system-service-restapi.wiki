## 1. Overview

The header area shall display logo, navigations tab and banner picture for every page.

From the main page, our website shall display all the "hot" items at the current time to attract customer's attention. On the side bar, the system should support customers to filter items based on the categories in the store. When they click to a category, the list of items will be display for customer to choose. For each item, it should display its name, price, discount (if applicable), and images. When anyone is ready to order, the system also provide them a way to notify staff to assist them right away.

There is a contact information area at the footer of every page.
## 2. Maintaining the Staff Privilege 

* Every staff has to clock in and out for their every single shift to help the admins keep track of who are working at the moment. To support this demand, the system will store a record of clock in/out of all staff and be able to display the record whenever an admin need it. 

* The staff will have the privilege to click to each table’s image to see its detail information. 

* If the staff click on the table’s name, it will show brief information about the table, such as date, time, name, floor number, status, and estimated order total.

  Table's status will be "available" as default. There are 3 type of status: out-of-service, available, and waiting to complete.

     * **out-of-service** (gray color): indicating this table is out of service and required call for service to either fix or replace.
   
     * **available** (green color): indicating this table is available and ready to serve.
   
     * **waiting to complete** (red color): indicating this table is serving customers and waiting to complete.

* If the staff click on the table’s image, they will see the table’s order in which include list of order’s items. The screen should display table’s name and staff’s name who is currently working.
 
  They can also add a new item to each table based on what customers ordered. To add an item to a table, the staff can either choose a category first, then select the corresponding item with the category or click to item's list to select a specific item. 

  The system should support "search" features which will help people to select items based on their category. For example, "hot" item category or "most popular" item. On top of that, the staff can perform basic operations related to every table, such as print receipt, print order, or make a payment.

> **Note:** The staff can’t modify (CRUD operations) any category as well as item in the system.

## 3. Maintaining the Admin Privilege 

> **Notes**: 
>  * **With those information has marked "bold", they are required**.
>  * **The admin technically can do everything that the staff can and cannot do**.
>  * **The admin will have all privilege to perform CRUD (Create, Read, Update, and Delete) operations for any data listed below.**



1. The admin can see the status of the store for the current date and time. The screen should display the following information: list of available tables, list of staff who are currently working in the store (it is desirable to have a clock in/out system for staff as mentioned above), list of top 5 selling items, list of out-of-stock items at that time, daily income so far, and top 4 categories which have most purchased items. There should be a download report button which download a report for the store's status described so far.

1. The admin can also manage their employee(staff) information. The screen should display the list of employees with their basic information, such as id, name, employee number, and date of hired. To look at more detail of employee information, the admin can click on an employee’s name. An employee information should include the following information: **name, employee number** (staff id), email, **phone, dob, SSN, date of hired, address (including street, city, state, and zip code)**, and notes or comments from admin. 

1.  Allowing admin to manage their store’s inventory. The screen should first display the list of all inventory in the store. There are 4 main inventories: raw material, finished goods, warehouse, and others. After clicking to an inventory’s name, the screen will direct users to the list of all items related to the selected inventory. At this time, the screen should also display the name of the selected inventory somewhere and allow users to navigate to another inventory-item page. 

     For each inventory-item, it should include the following information: **id, name, quantity, and unit**. For example, we create an inventory called “meat” which can be listed as raw material. When we click on “meat” inventory, the screen will be directed to the list of items of “meat” inventory. Then, we create an inventory-item named “beef” with “10” as its quantity and “lbs.” as its unit.

1. For statistic purpose, the admins will be able to query top-selling items based on daily, monthly, and yearly report. The system should provide users to download those records. 



 
