# Implemented-Transaction-Management
A Java JDBC-based Train Ticket Booking System demonstrating Transaction Management using Oracle Database. Implements seat availability management, ticket booking, payment verification, transaction commit, rollback, and Savepoints to maintain database consistency during the booking process.
Technologies Used

Java

JDBC

Oracle Database

SQL

JDBC Concepts Used

Connection

PreparedStatement

ResultSet

Savepoint

commit()

rollback()

setAutoCommit(false)

Main Operations

Check and lock seat availability.

Create a ticket booking.

Verify customer payment status.

Confirm booking if payment is successful.

Roll back changes to the savepoint if payment fails.

Objective

To understand how JDBC transaction management maintains data consistency and handles successful and failed database operations.
