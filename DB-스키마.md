## Database Schema
![데이터베이스스키마](https://user-images.githubusercontent.com/74225210/121212595-7953ba00-c8b8-11eb-93d5-d79303183463.png)


## Schematic Code
```javascript
Table user as U {
  id int [pk, increment] // auto-increment
  username varchar
  email varchar
  password varchar
  age int
  gender varchar
  location_id int [ref: > location.id]
  preference int [ref: > category.id]
  group_id int [ref: > group.id]
}

Table category {
  id int [pk, increment]
  name varchar
}
 
Table group_user {
  id int [pk, increment]
  group_id int [ref: > group.id]
  user_id int [ref: > U.id]
}

Table group {
  id int [pk, increment]
  name varchar
  admin int [ref: > U.id]
  description varchar
  category_id int [ref: > category.id] // inline relationship (many-to-one)
  location_id int [ref: > location.id]
  start_date datetime
  end_date datetime
}

Table location {
  id int [pk, increment]
  longitude varchar
  latitude varchar
  level int
}
```