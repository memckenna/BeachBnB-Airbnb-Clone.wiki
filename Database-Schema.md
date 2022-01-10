![airbnb-database-schema](https://raw.githubusercontent.com/jdrichardsappacad/mod-5-extra-resources/main/assets/dbschemas/airbnb.jpg)


## Users
| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| username       | STRING(30)    | NOT NULL         |
| email          | STRING(256)   | NOT NULL, UNIQUE |
| hashedPassword | STRING.BINARY | NOT NULL         |


## Bookings
| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| spotId         | INTEGER       | FK, NOT NULL     |
| userId         | INTEGER       | FK, NOT NULL     |
| startDate      | STRING(100)    | NOT NULL         |
| endDate        | STRING(100)    | NOT NULL         |

* `userId` references `Users` table
* `spotId` references `Spots` table

## Reviews
| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| userId         | INTEGER       | FK, NOT NULL     |
| spotId         | INTEGER       | FK, NOT NULL     |
| review         | TEXT          | NOT NULL         |

* `userId` references `Users` table
* `spotId` references `Spots` table


## Spots
| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| userId         | INTEGER       | FK, NOT NULL     |
| address        | STRING(256)   | NOT NULL         |
| city           | STRING(100)   | NOT NULL         |
| state          | STRING(100)   | NOT NULL         |
| country        | STRING(100)   | NOT NULL         |
| zipcode        | INTEGER       | NOT NULL         |
| name           | STRING(256)   | NOT NULL         |
| price          | NUMERIC(10,2) | NOT NULL         |

* `userId` references `Users` table

## Images
| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| spotId         | INTEGER       | FK, NOT NULL     |
| url            | STRING(256)   | NOT NULL, UNIQUE |

* `spotId` references `Spots` table


