# Wiki for Office Booking
### Business Rules that need to be implemented in this phase:
* Only possible to book seats for the next day for logging user.( Done)
* One user has the right to delete the booking by the own person.( Done)
* Once this seat is taken, then it can't be booked by another person.( Done)
* The person information will not be store in the database until him/she once books a seat.( Done)


### Business Rules already implemented for current phase:
* booking for next weekday opens at 4 PM
* no cancel booking deadline. 
* User who has booked a seat is visible with name.

### Business Rules/features for next phase:
#
0. More room should be in the map(Sales room, )
1. Mobile usage? 
2. check in(wall of shame)
3. Captcha, avoid scripting for booking, set same origin
4. Admin page for event booking: Chosen dates can be shown in a calender, and admin user can chose which room to book. when a specific room was taken then all the seats should be unavailable.
4. Admin page for a single seat booking: Chosen dates can be shown in a calender, and admin user can chose which seat to book. When a specific seat was taken then it should be unavailable until someone open it again.
5. Automatic cancellation at 9 AM for spots with unconfirmed arrivals?
6. Ipad in the office for registration for check in?
7. Wall of shame if you don't show up or cancel too late, can be forbidden to book for next day. 
8. Random seat, waiting list. 
9. booking for part of the day
10. Default showing date should be swifted  15.30

Technical improvement:
.net 8
Typescript 
Tests
websockets(Signal R)
### Considerations for frontend restructuring:
* Utilities folder?
* Folder structure of a component. Where/how to place css and lower level components?
