
```
//// -- LEVEL 1
//// -- Tables and References

// Creating tables
Table users {
  id int [pk, increment] // auto-increment
  firstName varchar
  lastName varchar
  email varchar
  PPLNumber int
  hours int
  aircraftId int
  hashedPassword varchar
  createdAt timestamp
  updatedAt timestamp
}

Table certifications {
  id int [pk, increment]
  name varchar
}

Table user_certifications {
  id int [pk, increment]
  userId int
  certificationId int
}
Table userRatings {
  id int [pk, increment]
  rating int
  review varchar
  userId int
  aircraftId int
}

Table aircraft {
  id int [pk, increment]
  year int
  make varchar
  model varchar
  tailNumber varchar
  IFR boolean
  numOfEngines int
  turbine boolean
  currentLocationId int
  homeAirportId int
  userId int
}

Table aircraft_images {
  id int [pk, increment]
  aircaftId int
  imageUrl varchar
}

Table airports {
  id int [pk, increment]
  IATACode varchar
  name varchar
  city varchar
  state varchar
}


Ref: "aircraft"."id" < "users"."aircraftId"

Ref: "users"."id" < "aircraft"."userId"

Ref: "users"."id" < "userRatings"."userId"

Ref: "aircraft"."id" < "userRatings"."aircraftId"

Ref: "airports"."id" < "aircraft"."currentLocationId"

Ref: "airports"."id" < "aircraft"."homeAirportId"

Ref: "users"."id" < "user_certifications"."userId"

Ref: "certifications"."id" < "user_certifications"."certificationId"


Ref: "aircraft"."id" < "aircraft_images"."aircaftId"
```