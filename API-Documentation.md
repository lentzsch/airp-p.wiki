## API Routes for Current MVP features

Main page and gallery specific routes
* Get a list of all available aircraft
   * `GET/api/gallery`

* Filter aircraft by airport
   * `GET/api/gallery/:airportId`

* Get all available airports
   * `GET/api/gallery/airports`

Aircraft specific routes
* Get more detailed info on a specific aircraft to book
   * `GET/api/aircraft/:aircraftId`

* Book an aircraft
   * `PUT/api/aircraft/aircraftId/book`

User and Session specific routes
* Sign up new user
   * `POST/api/user`

* Login
   * `POST/api/session/`

* Logout
   * `DELETE/api/session/`

* Restore session user
   * `GET/api/session`
