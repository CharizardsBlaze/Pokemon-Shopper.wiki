Feedback:

- We should do the calculation for total price in the front end, ie make API calls for the items, and render the total cost of all those items, instead of keeping the total cost in the database.

- Might be over thinking cart / session / sessionId tables in database. 

- One user to one cart

- seed data needs new table for addresses? Addresses should not be an object 

- add error handling on duplicate usernames, change RETURNING * to not include password

- getUser:
  - getUser too generic, "CheckIfUserPasswordIsValid" maybe?
  - get statement isn't 'logging in user'
  - make all queries not return password, except for the loggin password, so they can be compared. then delete password before it is returned
 
Error handling:
- next().status is not a thing
- res.status(500).send({name: message: ....})

Log In:
- We can return the token and the user, but maybe just the token in this case

Test specs: 
- randomize everything inside the test so that it's randomized every time and so that we don't have to take any input values

Rendering:
- practice vertical rendering, like if someone does the cart, do the cart api calls, and build the React components. Then share them to skeleton later


Products: 
- Only make api calls for the information you are rendering
  - then when you click the details button, you make another api call for the ONE product and re-render ALL the information for that one product
  - don't have more information in your calls than you are gong to use