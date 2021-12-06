| Syntax      | Description |
| ----------- | ----------- |
| Header      | Title       |
| Paragraph   | Text        |

| Syntax      | Description |
| ----------- | ----------- |
| Header      | Title       |
| Paragraph   | Text        |


Table Users {
  id integer
  username varcharacter(255)
  email varcharacter
  password varcharacter
}

Table Spots {
  id integer
  title varcharacter
  description text
  datePosted datetime
  userId integer
}

Table Bookings {
  id integer
  reservationTime datetime
  description text
  userId integer
  spotId integer
}

Table Reviews {
  id integer
  title varcharacter
  rating integer
  content text
  userId integer
  spotId integer
}
