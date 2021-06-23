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



## comments

> As a logged in user, I want to be able to post a comment to an extension so that I can express my opinion about that extension. I also want to be able to edit or delete my comment later.

1. Given that I’m a logged in user and I’m on the homepage and when I view an extension, then the system will display a list of comments for that extension and a “Comment” button at the top of the list of comments for that extension.
  * When I click on the “Comment” button
     * then I will be redirected to a Comment Form page.
        * When I fill out all of the form fields and click the “Add Comment” button 
        * then the system will save my comment and show my comment with my profile picture at the bottom of the list of comments. 
        * When I do not complete all form fields 
              * then I will be prompted to either complete the fields or cancel my comment. When I cancel a comment then I will be redirected to the home page.

2. As a user who is not logged in, I want to be able to read posted comments and have easy access to the option to either create an account or log into an existing account so that I can post a comment.
  * Given that I am a logged-out user and when I am on the home page 
     * then I will be able to see comments posted but I will not be able to see the buttons to create, edit, or delete comments. 
     * then I will be able to see a prompt that says “Log in or create an account to post a comment!”.
           * When I click on the link that applies to my goals 
              * then I will be redirected to the appropriate page (i.e., login page or create an account page).

## profile page

1. As a logged in user I want to be able to view my profile page and edit my profile information when I am on my profile page.
  * Given that I’m a logged in user, the nav bar will include my user icon. When I hover over my user icon a ‘profile’ button will be displayed. 
    * When I click on ‘profile’ I should be redirected to my profile page, which will include a picture of me (editable), my activity (what extensions I have upvoted), my following page (who I am following), and my followers page (other users that are following me).

2. As a logged out user, the user icon (where logged in users will be able to navigate to their profile page), will be replaced with ‘sign in’ and ‘sign up’ buttons. 



Given that I'm at the / route as a signed in user
I will see a list of Extensions
There will be a section of the Top 5 (or ascended extensions)
There will be a section of the next ten highest voted extensions
Each Extension will have:
A preview Summary
An upvote and downvote arrow
An extension Icon
A name of who created it
A comments section
Clicking any of these options will take you to their respective addresses
 
Given that I'm at the / as guest user
There will be a sample preview of the top ten apps
You will be able to see:
The preview Summary
The current Points (upvote and downvote)
A "Hidden" comments section
The name of who created the app
The extension Icon
Clicking any of these options will take you to a Create new user page
