# Wiki for Office Booking
### Business Rules that need to be implemented in this phase:
* Only possible to book seats for the next day for logging user.( Done)
* One user has the right to delete the booking by the own person.( Done)
* Once this seat is taken, then it can't be booked by another person.( Done)
* The person information will not be store in the database until him/she once books a seat.( Done)
* Captcha

### Business Rules for next phase:
* booking opens at 4 PM
* check in?
* Deadline to cancel booking at 10 PM
* Deadline to register arrival at 9 AM
  * Tablet in the office with admin login for registration(generic user)
  * Automatic cancellation at 9 AM for spots with unconfirmed arrivals?
  * Wall of shame if you don't show up or cancel too late, can be forbidden to book for next day. 
* User who has booked a seat is visible, possibility to contact the person if needed 

Question: 1 .Shall we have two overviews, a overview of the seats for current day, and a overview for available seats for tomorrow?
1. Mobile usage? 
3. Guid for entra ID identifier.
4. Coming new event, like courses which will take all the seats? shall we show this information?

### Considerations for frontend restructuring:
* Utilities folder?
* Folder structure of a component. Where/how to place css and lower level components?
