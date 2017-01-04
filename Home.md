Welcome to the Railway-Reservation-System wiki!

OVERVIEW
The core database consists of records for train routes, schedules, and the stations. The project then extends the database to provide a railway reservation functionality which allows the user to:
1. Authenticate into the framework
2. Book or cancel tickets
3. Get train schedules and routes 
4. Check their current booking status
5. Provide feedback regarding the trains and stations. 

DESCRIPTION
The train system in India is quite complex. Each train has a start and end station with its varied frequency between them. Trains have a pre-specified route consisting of the arrival and departure times at the various stations that incur along the route. Moreover, they contain a variety of coach types along with their corresponding fares and capacity. Each station consists of multiple platforms and distinct address. 
This topology is further extended so that users can make use of the above system more optimally. Each authenticated user has his/her details along with their identity proofs. The user is then able to perform any of the following operations: 
1. Check the route of various trains, schedule, and their respective fare in order to plan a journey along with filters, catering to user’s ease.
2. Book a train with his/her respective user id. While booking, the user has the ability to choose only valid trains, date of journey, coach type, start and end stations along with the number of seats to book (consisting of passenger details) and get the total fare for the booking. Upon reserving a ticket, the user is greeted with a PNR (Passenger Name Record) and the corresponding status of the booking indicating whether its is confirmed or not. 
3. Inquire about the current booking status.


Some information regarding the database will only be accessible through the admin account. The admin can also accumulate statistics regarding trains and stations, access passenger list, book and cancel a ticket, add or remove trains/passengers etc.

The database also provides authentication for the users so that they are the only one to access their booking information. The user is able to set password corresponding to a valid user id and also set a security question, in case they forget their password. In such scenario, the user is sent an email with a system generated a password to reset his/her account.

Feedback for the trains and stations is also integrated into the database which is filled up by the passengers as per their desire. This serves to improve the present conditions of the stations and trains and make them customer-friendly.

