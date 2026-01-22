**Format**: 
* What did you do? 
* What will you do? 
* Any blockers?

## Last Week (Jan 12-16)

### Jacob

### Kim
1. I did:
* Set up and managed project repository on github
* Created Ticket entity with many to one relationship with Employee entity
* Added three ticket endpoints with getAllTickets, getTicketById, and createTicket methods
* Implemented TicketDTO with nested EmployeeInfo class to return ticket details with sanitized employee info (no password exposure)
* Implemented a custom exception to handle invalid ticket id
* Tested all endpoints in Postman successfully
2. I will:
* Add update and delete ticket with exception handling
3. Blockers: N/A
***


### Parth

## Jan 20

### Jacob

### Kim
1. I did:
* Added PUT and DELETE endpoints for tickets
* Tested all endpoints in Postman successfully
* Started working on Employee Dashboard
2. I will:
* Display tickets table for current logged in Employee
* Create submit ticket form
3. Blocker: N/A


### Parth

## Jan 21

### Kim
1. I did:
* Display all tickets that the current logged in Employee created
* Employee can edit (cannot edit ticket status, that's for manager) & delete ticket 
2. I will:
* Integrate with the App Log in Auth
* Retrieve current user id in order to create a ticket (request body required a createdById field)
3. Blockers: N/A

## Jan 22

### Kim
to do:
fetch ticket tie to current user only