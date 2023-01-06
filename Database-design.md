Table #1 Users
Column #1 ID unique
Column #2 Username unique
Column #3 Password 
Column #4 Email unique - text
Column #5 First Name - text
Column #6 Last Name - text
Column #7 address for shipping or have in checkout? - text
Column #8 Phone number for password reset? - text
Column #9 Active - boolean

Table #2 Category
Column #1 ID unique
Column #2 name - text
Column #3 description - text
Column #4 Active - boolean

Table #3 Cards(Product)
Column #1 ID unique
Column #2 Item Name - text
Column #3 Description - text
Column #4 Price - text
Column #5 Category ID join on category - text
Column #6 Created on - date
Column #7 Active - boolean


Table #4 Session Total
Column 1 ID - unique
Column 2 user ID join users - text
Column 3 Total - text
Column 4 active - boolean


Table #5 Cart Item
Column #1 ID - unique
Column #2 Session ID join on Session Total
Column #3 Product ID joins product - text
Column #4 Quantity - text
Column #5 Active - boolean

CREATE TABLE users (
        id SERIAL PRIMARY KEY,
        username VARCHAR(255) UNIQUE NOT NULL,
        "firstName" VARCHAR(255) NOT NULL,
        "lastName" VARCHAR(255),
        password VARCHAR(2550) NO NULL,
        "emailAddress" VARCHAR(255) UNIQUE NOT NULL,
        "phoneNumber" VARCHAR(255) UNIQUE
        );
    CREATE TABLE products (
        id SERIAL PRIMARY KEY,
        name VARCHAR(255) UNIQUE NOT NULL,
        price INTEGER NOT NULL,
        "imageUrl" VARCHAR(255)
        );
    CREATE TABLE product_category (
        id SERIAL PRIMARY KEY,
        name VARCHAR(255) UNIQUE NOT NULL,
        product_id INTEGER REFERENCES products(id)
         );
    CREATE TABLE product_inventory (
        id SERIAL PRIMARY KEY,
        quanitity INTEGER NOT NULL,
        product_id INTEGER REFERENCES products(id)
        );




