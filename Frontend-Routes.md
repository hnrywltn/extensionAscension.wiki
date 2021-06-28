# User-facing routes

## front-end

### /
> This page displays 10 products and gives you the option to either log-in or sign-up.

***
### /log-in
> This page displays a form for taking in username and password that will redirect you to the home page on submit.
  * get /users/log-in
  * post /users/log-in
***
### /register
> This page displays a form for taking in name, username, email and password/confirm password that will redirect you to the home page on submit. 
  * get /users/register
  * post /users/register 
***
### /profile/:id/
> This page will have products by user.
***
### /product
> This is where we will be directed from the add product button. These routes will be used to find, delete, and create products. 
  * post
  * /product/:id/comment
    * post
***
### /product/:id
> This shows a specific product with all related comments.
