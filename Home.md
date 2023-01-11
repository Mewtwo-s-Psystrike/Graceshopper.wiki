Welcome to the Graceshopper wiki!


Seed.js
rebuildDb

seedData.js
Drop tables
Create tables
Create INITIAL CARS (title, year, make, model, description, color, price, and inventory quantity)
Create INITIAL USERS (email(UNIQUE), password requirements(min:15char, [special characters])… us as initial users )

Users.js
- bcrypt / hash necessary 
be able to retrieve user (getUser, getUserById, getUserByUsername)

Cars.js
- getAllCars, getCarsById, getCarsByTitle, createCars, updateCars, deleteCars

Cart.js
- getCart(userId), createCartItems, getCartItemsById, addCarToCart, deleteCarFromCart, updateCart

Client.js
create a processing environment (.env)
Reject / authorize users 
Utilize ConnectionString

Index.js
- export db 

Jaycee: Users (register / login)
Andy: Cart
Nicholas: Cars (createCars, editCars)
Marcus: Cars (getAllCars, deleteCars)
Marcus: Front-End(Routes / Links, Components)


**CARS**
- Must have title, description, price, and inventory quantity
- Must belong to at least one category
- If there is no photo, there must be a placeholder photo used

**USERS**
- Users must have a valid email address
- Users email must be unique

**ORDER**
- Orders must belong to a user OR guest session (authenticated vs unauthenticated)
- Orders must contain line items that capture the price, current product ID and quantity
- If a user completes an order, that order should keep the price of the item at the time when they checked out even if the price of the product later changes

**REVIEWS**
- All reviews must belong to a product
- All reviews must belong to a user
- All reviews must be at least X characters

**CART**
cart should be able to hold items for users that have an account

