Member One - Architecture

Architectural Layer and Steps: 
 I am focusing on the Backend Application and Data Access Layer; This layer is responsible for handling reported items,searching for matching lost and found items, verifying ownership,and storing information in the database.
 
   It helps users find their missing item by checking whether someone has already reported or recovered the item.It also helps help prevent people from claiming item that doesn't belong to them by verifying ownership before an item is returned.
   
  It helps the system process users'reports and manage information properly. It also connects the application to the database so that information can be stores and retrieved when needed.
  
  The system also allows users to provide important information such as the description of the item, location where it was found,the date and time and a picture if available. This information makes it easier to identify and return lost items to their rightful owners.

  API/ROUTES
  
  The API or Routes is responsible for receiving requests from users and directing them to the appropriate part of the system. For example, when a student wants to report a missing item, the system collects information such as the type of item, its description, the student's details and the last known location of the item. This information is then sent to the appropriate backend  section  for procecessing.
  
  BUSINESS LOGIC
  
  This component is responsible for processing the information provided by the student. In our Lost and Found Management System, it checks reported items, searches for possible matching lost and found item. Its main purpose is to help student locate their missing items and ensure the recovered items are returned to their rightful owners.

  AUTH/MIDDLEWARE
    This is responsible for checking and controlling access to the system. In our Lost and Found Management System, it ensures that student login with valid details before accessing certain features. It protects student's information and prevent unauthorized people from accessing the system.

  DATA ACCESS LAYER
  
    This is responsible for communicating with the database. In our Lost and Found Management System, it stores information about lost and found items, retrieves record and update information when an item is recovered or returned to its rightful owner.

WHY I CHOSE THIS TECHNOLOGY

  I chose Node.js with Express because JavaScript is useful for handling backend operations.   Node.js helps process students's request, handle information submitted through the system, and communicate with the database
  I chose Express because it's makes it easier to create routes. It will help our Lost and Found Management System easier to develop, organize, and manage.
  Using Node.js and Express makes it easier for students to report  and find their missing items. we can also protect the student's personal information and prevent unauthorized access to their details.



