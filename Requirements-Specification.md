# Requirements Specification
 
## Basics
* System must be capable of logging calls for support
* System must be capable of viewing open and closed calls
* System must be able to handle printers and cartridges
 
## Administration
* System should have an administration console
* System will have ability to manage and log for multiple desks from a single interface
* System should have identification (logo and descriptors) for each service desk
 
## Users
* System should make authorising users for being assigned jobs simple and easy
* System should allow for easy changes to colours for authorised users
 
## Statistics
* System should have statistical analysis
* System requires date range searching for statistical purposes
* System desires a pie chart for statistics
 
## Misc
* System desires modifiable column view for calls - not implemented
* System requires updated job completion reasons
* System requires updated job log reasons
* System requires updated user detection for logging
 
## Print System
* System requires ability to add and remove printers from supply
* System requires ability to add cartridges against a printer
* System requires ability to change cartridge prices
* System requires statistical data relating to printing
* System requires function to be run to log cartridge after ticket closure *NEW*
 
 

# Tests
 
_User added to authorised users_
By typing a username in and pressing add user, a user should be added to the authorised users list.
 
_User removed from authorised users_
By selecting authorised user(s) from a list and pressing remove user(s), the selected user(s) should be removed from the authorised users list
 
_User colour change_
By selecting an authorised user, the authorised user colour should be available to change. By changing the colour, the authorised users tickets will change to the related colour.
 
_A user logs a ticket_
A user should be able to log a ticket with their username automatically associated with the ticket. The user should be able to enter a location by typing it, select a reason from a drop down list, a service desk (if appropriate) to log it against and details of the ticket. Once entered the user should be able to press log call to allocate a ticket.
 
_User logs a ticket_
An email should be generated and sent to the authorised users for the associated helpdesk.
An email should be sent to the user who logged the ticket informing them of the details of the ticket just logged.
 
 
 
