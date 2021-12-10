## Users
| Column Name | DataType |  details     |
| ----------- | ----------- | ----------- | 
| id | integer|  not null, primary key  |
| username  | string |   not null, unique |
| email|string | not null, unique |
|hashed_password| string.binary | not null |


## Spots
| Column Name | DataType |  details |
| --------    | -------- | -------- |
| id | integer|  not null, primary key  |
| title | string | not null |
| description | text | not null |
| userId | integer | not null, foreign key |

## Pictures
| Column Name | DataType |  details |
| --------    | -------- | -------- |
| id | integer|  not null, primary key  |
| spotId | integer | not null, foreign key |

## Bookings
| Column Name | DataType |  details |
| --------    | -------- | -------- |
| id | integer|  not null, primary key  |
| check-in | dateonly | not null, unique |
| check-out | dateonly | not null, unique |
| description | text |  |
| userId | integer | not null, foreign key |
| spotId | integer | not null, foreign key |

## Reviews
| Column Name | DataType |  details |
| --------    | -------- | -------- |
| id | integer|  not null, primary key  |
| title | string | not null |
| rating | integer | not null |
| content | text | |
| userId | integer | not null, foreign key |
| spotId | integer | not null, foreign key |

###

![db diagram](https://github.com/JacobNicotra/authenitcat-me/blob/main/LairBnB_db_diagram.png)
