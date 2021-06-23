## log in, log out
1. Given that I'm coming to E-A for the first time.
  * When I navigate to the `/` page route
    * Then I will be redirected to a welcome page
      * This page will be simplistic 
      * Include photo background
      * An about section explaining what the site is
      * The top three VSC extensions
      * Continue as guest button
        * When clicked, I will be redirected to `/` route as guest user
      * Signup button
        * When clicked, I will be redirected to `/signup-page` route
2. Given that I'm on the signup-page route for the first time
  * I will be given a form that will accept
    * Photo options
    * A field to enter a url link for a photo (optional)
    * username
    * name
    * password
    * submit button
      * When I hit the submit button, I will be redirected to the `/` route as a signed in user
    * If any part of the form isn't filled out correctly there will be a page reload and an error message
      * Please fill out entire form
      * Invalid Name
      * Invalid Username
      * Invalid Password
3. Given that I'm at the `/` as guest user
  * There will be a a navbar that includes
  * login button
    * redirect to `/login`  route
  * search bar
  * signup button
  * a link per route that doesn't include anything that relies on an account
4. Given that I'm at the `/` route as a signed in user
  * There will be a navbar that includes
  * logout button
  * profile button
  * search bar
  * a link per route(excluding signup page)
5. Given that I'm at the `/login` route as a logged out user
  * There will be a form that accepts
    * username
    * password
    * submit button
      * When Submitted, redirect to / as a logged in user
    * If any part of the form isn't filled out correctly there will be a page reload and an error message
      * Please fill out entire form
      * Invalid Username
      * Invalid Password



## 