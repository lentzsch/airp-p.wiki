# **Database Schema**

## `users`

| column name      | data type | details               |   |   |
|------------------|-----------|-----------------------|---|---|
| id               | integer   | not null, primary key |   |   |
| firstName        | string    | not null              |   |   |
| LastName         | string    | not null              |   |   |
| email            | string    | not null, unique      |   |   |
| PPLNumber        | integer   | not null, unique      |   |   |
| certificationsId | integer   |                       |   |   |
| hours            | integer   | not null              |   |   |
| aircraftId       | integer   |                       |   |   |
| hashedPassword   | string    | not null              |   |   |

## `aircraft`

| column name       | data type | details               |   |   |
|-------------------|-----------|-----------------------|---|---|
| id                | integer   | not null, primary key |   |   |
| year              | integer   | not null              |   |   |
| make              | string    | not null              |   |   |
| model             | string    | not null              |   |   |
| tailNum           | string    | not null, unique      |   |   |
| IFR               | boolean   | not null              |   |   |
| numOfEngines      | integer   | not null              |   |   |
| turbine           | boolean   | not null              |   |   |
| imagesUrl         | string    | not null              |   |   |
| currentLocationId | int       | not null              |   |   |
| homeAirportId     | int       | not null              |   |   |
| userId            | int       |                       |   |   |
* `currentLocationId` references `airports` table
* `homeAirportId` references `airports` table
* `UsersId` references `users` table

## `aircraft_images`

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| aircraftId  | integer   | not null              |   |   |
| imageUrl    | string    | not null, unique      |   |   |
* `aircraftId` references `aircraft` table

## `airports`

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| IATACode    | string    | not null              |   |   |
| name        | string    | not null              |   |   |
| city        | string    | not null              |   |   |
| state       | string    | not null              |   |   |

## `reviews`

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| rating      | int       | not null              |   |   |
| review      | text      |                       |   |   |
| userId      | int       | not null              |   |   |
| aircraftId  | int       | not null              |   |   |
* `userId` references `users` table
* `aircraftId` references `aircraft` table

## `user_certifications`

| column name     | data type | details               |   |   |
|-----------------|-----------|-----------------------|---|---|
| id              | integer   | not null, primary key |   |   |
| userId          | int       | not null              |   |   |
| certificationId | int       | not null              |   |   |
* `userId` references `users` table
* `certificationId` references `certifications` table

## `certifications`

| column name | data type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| name        | string    | not null              |   |   |

