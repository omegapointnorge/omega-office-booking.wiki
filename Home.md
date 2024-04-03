# Wiki for Office Booking
### Business Rules that need to be implemented in 1st phase (25 Jan 2024):
* Only possible to book seats for the next day for logging user.( Done)
* One user has the right to delete the booking by the own person.( Done)
* Once this seat is taken, then it can't be booked by another person.( Done)
* The person information will not be store in the database until him/she once books a seat.( Done)

### Business Rules that need to be implemented in 2nd phase (1 mar 2024):
* booking for next weekday opens at 4 PM( Done)
* no cancel booking deadline. ( Done)
* User who has booked a seat is visible with name.( Done)
* Admin user with privilege for event booking: Chosen dates can be shown in a calendar, and admin user can chose which room to book. when a specific room was taken then all the seats should be unavailable. When a specific seat was taken then it should be unavailable until someone open it again. ( Done)
* Admin page for deleting others bookings ( Done)
*. Admin user can use calendar to book longer time for a seat( Done)
*. Captcha, avoid scripting ( Done)
*. Mobile usage improvement? ( Done)
*. More room should be in the map(Sales room), and Sales person should have default booked place, unless they cancel the booking for those day( This requirement has been changed in 3 April)

### Not confirmed Business Rules/features for next phase:

5. Automatic cancellation at 9 AM for spots with unconfirmed arrivals?
6. Ipad in the office for registration for check in?
7. Wall of shame if you don't show up or cancel too late, can be forbidden to book for next day(week)? 
8. Random seat, waiting list. ?
9. booking for part of the day?
10. Default showing date should be swifted  15?

### updated Business Rules(3 April 2024):
"The sales room should be off-limits so no spaces can be booked here.
The room where Marie and Christian were sitting now has 3 available spaces that can be included in the office booking.
This room is reserved for the Imatis team every Friday.
Every other Wednesday, the chiropractor comes, so the room is reserved." 

Technical improvement:
.net 8 (Done)
Typescript (Done)
Tests( Partially Done)
websockets(Signal R)

### Considerations for frontend restructuring:
* Utilities folder?
* Folder structure of a component. Where/how to place css and lower level components?
