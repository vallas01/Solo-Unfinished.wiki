## Login
> A user can login from a login page.
* GET /login

## Signup
> A new user can sign up from a login page.
* GET /signup

## Marinas
> Upon a user logging in or signing up, they are directed to the home page, which displays all of the currently available spots for stay.
* GET /marinas
> A user can view a selected marina.
* GET /marinas/:_marinaId_
> A user can post their marina.
* POST /marinas/new
> A user who has posted a spot available for stay can delete that marina.
* DELETE /marinas/:_marinaId_

## Bookings
> User navigates to the form which allows them to submit a booking
* GET /marina/:_marinaId_/bookings
> A user can view their current bookings.
* GET /user/:userId/bookings
> A user can delete their booking.
* DELETE /bookings/:_bookingId_