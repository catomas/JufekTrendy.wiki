### PDF Generator:
Controllers/User/OrderController.php

function createPDF

function downloadPDF

Line 142-168

Generate a PDF file with order's information, this functionality is for regular users type where the system will generate a file with .pdf extension in which the user will be able to visualize all the information related to the order he/she has placed, including the total amount paid, the date it was placed, the date the order will be delivered, the status of the order, the payment method used, among other aspects. 

### Excel Generator
Exports/OrdersExport.php(All)

Controllers/User/OrderController.php

function export

Line 169-171

Generate an Excel file with all the orders that a user has performed, this functionality is for regular users where the system will generate a file with .xlsx extension related to the user that is logged in at that moment in which he/she will be able to see all the orders associated to his/her name. 

### Product Search Engine
Controllers/User/SearchController.php (all)

Product search engine, as part of a regular user's view, a search engine was implemented to make it easier for the user to find products that catch his or her attention. 

### Filter
Controllers/Admin/*
 
function sort(sort)

Line 70-90

Filter, as part of an admin user's view, there are different options for classifying the information being listed by the system, among these options we have sort by ID, sort by name, or sort by price, this filter can be used from the different views related to listing the information.  
