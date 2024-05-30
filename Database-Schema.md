## two features
[![database-schema-2-features.png](https://i.postimg.cc/T2qQcrXY/database-schema-2-features.png)](https://postimg.cc/yWxF13dw)
## four features
![Database Schema Image](https://i.postimg.cc/65T8fnkk/Untitled.png)

### User Table
```
Table User {
  id integer [primary key]
  firstname varchar
  lastname varchar
  username varchar
  email varchar
  hashed_password varchar
  created_at timestamp
  updated_at timestamp 
}
```

### Product Table
```
Table Product {
  id integer [primary key]
  user_id integer
  name varchar
  price decimal
  description varchar
  category varchar
  return_accepted bool
  created_at timestamp
  updated_at timestamp 
}
```

### Product Image Table
```
Table ProductImage {
  id integer [primary key]
  product_id integer
  image_url varchar
  created_at timestamp
  updated_at timestamp 
}
```

### Review Table
```
Table Review {
  id integer [primary key]
  user_id integer
  product_id integer
  review varchar
  rating integer
  created_at timestamp
  updated_at timestamp 
}
```

### Cart Table
```
Table Cart {
  id integer [primary key]
  user_id integer
  product_id integer
  quantity integer
  total_price decimal
  status varchar
  created_at timestamp
  updated_at timestamp 
}
```

### Favorite Table
```
Table Favorite {
  id integer [primary key]
  user_id integer
  product_id integer
  created_at timestamp
  updated_at timestamp 
}
```


--- 
