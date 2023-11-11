
![Database Schema Diagram](https://github.com/AnthonyBronca/FireBnB/assets/95654116/963c459c-9559-4b1e-a6b6-1dc6ff57d277)

```sql
Table images {
  user_id integer
  spot_id integer
  created_at timestamp
  update_at timestamp
}
```
```sql
Table users {
  id integer [primary key]
  username varchar
  email varchar
  bio varchar
  isHost boolean
  created_at timestamp
  update_at timestamp
}
```
```sql
Table spots {
  id integer [primary key]
  address varchar
  zipcode integer
  city varchar
  state varchar
  spot_type varchar
  description text [note: 'Content of the spot']
  user_id integer
  available boolean
  created_at timestamp
  update_at timestamp
}
```
```sql
Table reviews{
  id integer [primary key]
  user_id integer
  spot_id integer
  image_id integer
  score integer
  review varchar
  created_at timestamp
  update_at timestamp
}
```
```sql
Table bookings{
  id integer [primary key]
  start_date timestamp
  end_date timestamp
  spot_id integer
  user_id integer
  active boolean
  cancelled boolean
  created_at timestamp
  update_at timestamp
}
```
```sql
Ref: "users"."id" < "images"."user_id"
```
```sql
Ref: "spots"."id" < "images"."spot_id"
```
```sql
Ref: "users"."id" < "spots"."user_id"
```
```sql
Ref: "users"."id" < "bookings"."user_id"
```
```sql
Ref: "bookings"."spot_id" <> "spots"."id"
```
```sql
Ref: "spots"."id" < "reviews"."spot_id"
```
```sql
Ref: "users"."id" < "reviews"."user_id"
```
```sql
Ref: "images"."user_id" < "reviews"."image_id"
```