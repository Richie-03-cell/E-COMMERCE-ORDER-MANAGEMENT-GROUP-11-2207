DATABASE DESIGN

E-Commerce Order Management System

1. Introduction

This document describes the database structure for the E-Commerce Order Management System developed using C#.

2. Database Tables

A. Products Table

Stores information about products available for sale.

Field| Data Type
ProductID| INT (Primary Key)
ProductName| VARCHAR
Description| VARCHAR
Price| DECIMAL
Quantity| INT

B. Customers Table

Stores customer information.

Field| Data Type
CustomerID| INT (Primary Key)
FullName| VARCHAR
PhoneNumber| VARCHAR
Email| VARCHAR
Address| VARCHAR

C. Orders Table

Stores customer orders.

Field| Data Type
OrderID| INT (Primary Key)
CustomerID| INT (Foreign Key)
OrderDate| DATE
TotalAmount| DECIMAL
OrderStatus| VARCHAR

D. Delivery Table

Stores delivery information.

Field| Data Type
DeliveryID| INT (Primary Key)
OrderID| INT (Foreign Key)
DeliveryAddress| VARCHAR
DeliveryDate| DATE
DeliveryStatus| VARCHAR

3. Database Relationships

- One customer can make many orders.
- One order belongs to one customer.
- One order can have a delivery record.
- One delivery record belongs to one order.

4. Conclusion

The database will help the system manage products, customers, orders and delivery tracking efficiently.
