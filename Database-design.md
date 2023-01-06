Table #1 Users <br>
Column #1 ID unique <br>
Column #2 Username unique <br>
Column #3 Password  <br>
Column #4 Email unique - text <br>
Column #5 First Name - text <br>
Column #6 Last Name - text <br>
Column #7 address for shipping or have in checkout? - text <br>
Column #8 Phone number for password reset? - text <br>
Column #9 Active - boolean <br>
 <br>
Table #2 Category <br>
Column #1 ID unique <br>
Column #2 name - text <br>
Column #3 description - text <br>
Column #4 Active - boolean <br>
<br>
Table #3 Cards(Product)  <br>
Column #1 ID unique <br>
Column #2 Item Name - text <br>
Column #3 Description - text <br>
Column #4 Price - text <br>
Column #5 Category ID join on category - text <br>
Column #6 Created on - date <br>
Column #7 Active - boolean <br>
<br>

Table #4 Session Total <br>
Column 1 ID - unique <br>
Column 2 user ID join users - text <br>
Column 3 Total - text <br>
Column 4 active - boolean <br>
<br>

Table #5 Cart Item <br>
Column #1 ID - unique <br>
Column #2 Session ID join on Session Total <br>
Column #3 Product ID joins product - text <br>
Column #4 Quantity - text <br>
Column #5 Active - boolean <br>
<br>
<br>
CREATE TABLE users ( <br>
     id SERIAL PRIMARY KEY,
     username VARCHAR(255) UNIQUE NOT NULL,
     "firstName" VARCHAR(255) NOT NULL,
     "lastName" VARCHAR(255),
     password VARCHAR(255) NOT NULL,
     "emailAddress" VARCHAR(255) UNIQUE NOT NULL,
     "phoneNumber" VARCHAR(255) UNIQUE
     );
<br>
CREATE TABLE products (
        id SERIAL PRIMARY KEY,
        name VARCHAR(255) UNIQUE NOT NULL,
        price INTEGER NOT NULL,
        "imageUrl" VARCHAR(255)
        );
<br>
    CREATE TABLE product_category (
        id SERIAL PRIMARY KEY,
        name VARCHAR(255) UNIQUE NOT NULL,
        product_id INTEGER REFERENCES products(id)
         );
<br>
    CREATE TABLE product_inventory (
        id SERIAL PRIMARY KEY,
        quanitity INTEGER NOT NULL,
        product_id INTEGER REFERENCES products(id)
        );