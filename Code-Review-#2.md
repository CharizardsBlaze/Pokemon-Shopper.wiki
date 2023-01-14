Jaron spelt Bd instead of Db

- Registering user: unique email / username: Make sure proper error is bubbling up depending on username / email

- Product type: 1,2,3 => 1: normal, 2: water, 3: fire.....
something maybe to implement to stop storing duplicate data
Would reference lookup table for the type
Maybe also implement for condition and rarity?
(grading scales: https://gmagrading.com/about/grading-scale/ )
Fair, Good, Very Good, Near Mint, Mint
Normal, holo, reverse holo, ...?
Description field? 

database table naming standards: snake case for 'references' tables, camel case for non 'references' tables 

getCartItemsByUserId: make cartItem variable plural

deleteCartItemsByUserId: maybe name it different so that it's clearer we are 'clearing' the cart and not like, removing a table or something
apiRouter: /clear? 

deconstructing in database / api calls: sending req.body should handle what we are passing, instead of deconstructing 
- what should be in req.body, what the user is sending, etc. Making it explicit so it's easier to read and more reliable.

getOneProduct db function => getOneProductById /// naming conventions

createUser function needs to return the user Id as well.

error handling in database functions: error messages are not actually getting sent anywhere, might not need try/catch in db functions if we handling the errors in api.
Do we want database functions to log errors, might not need that. Every error needs to be handled in every api call though.
console.error
throw error

verifyUser => What happens if there is no user? Make code more robust, ie if there is no user in the database, return null or false, or throw an error. 

consistence of result.

testing specs: create 'fake user' function to stop repeating 'create fake user' code.















