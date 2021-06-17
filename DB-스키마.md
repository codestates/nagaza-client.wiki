## Database Schema
![데이터베이스스키마](https://user-images.githubusercontent.com/71033487/122416081-69785c00-cfc3-11eb-8804-e8888bcafe57.png)


## Schematic Code
```javascript
Table users {
  id int [pk, increment] // auto-increment
  username varchar
  email varchar
  password varchar
  social boolean
  social_id int
  age int
  gender varchar
  location varchar
}

Table category_user {
  user_id int [ref: > users.id]
  category_id int [ref: > categories.id]
}

Table categories {
  id int [pk, increment]
  name varchar
}
 
Table group_user {
  group_id int [ref: > groups.id]
  user_id int [ref: > users.id]
}

Table groups {
  id int [pk, increment]
  name varchar
  admin int [ref: > users.id]
  description varchar
  category_id int [ref: > categories.id] // inline relationship (many-to-one)
  location varchar
  start_time string
  end_time string
  date string
}
```