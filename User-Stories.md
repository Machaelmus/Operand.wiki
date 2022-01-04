# Users
## Signup
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a signup form.
  * While on the `/signup` page:
    * I would like to use a form to sign up for an account using an email, username, and password.
    * Upon successful form submission, I'd like to be logged in to the site and redirected to the `/home` page.
* When I enter erroneous information into the signup form
  * I would like to be know what information was incorrect
    * So that I can signup again, entering the proper information
## Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log in form.
  * While on the `/login` page
    * I would like to be able to enter my username and/or email and password into a form
    * Upon successful form submission, I'd like to be logged in to the site and redirected to the `/home` page.
* When I enter erroneous information into the log in form
  * I would like to know what information was incorrect
    * So that I can log in again, entering the correct information
## Log Out
* As a registered and authorized user, I want to be able to log out of the website via a button
  * While on any page of the site:
    * I would like to have access to click a button to log out of my account and be redirected to the `splash` page
      * So that I can protect my privacy and keep my information secure
## Demo User
* As an unregistered and unauthorized user, I would like to have easy access to a button that allows me access to the site without signing up or logging in.
  * While on the `splash` page:
    * I can click on the `Demo User` button to log in and access the site as a registered and authorized user.
      * So that I can test the site without entering credentials.
# Discussions
## Creating
* As a registered and authenticated user, I should be able to create a new discussion
  * While on the `/topics/discussions` page:
    * I can click on a clearly defined `New Discussion` button
      * So that I can create a new discussion among users on the site 
## Reading
* As a registered and authenticated user, I should be able to read any discussion on the website
  * While on the `/topics/discussions` page:
    * I can select any discussion and view the prompt as well as the replies
      * So that I can interact with the post or reply to it
## Updating
* As a registered and authenticated user, I should be able to update any discussion that I've made on the website
  * While on the `/topics/discussions/:id` page:
    * I can click a clearly defined `Edit Post` button
      * So that I can update my post

## Removing
* As a registered and authenticated user, I should be able to remove any discussion that I've created on the website
  * While on the `/topics/discussions/:id` page:
    * I can click on a clearly defined `Remove Post` Button
      * So that I can remove my post entirely from the website
# Replies
## Create
* As a registered and authenticated user, I should be able to create a reply to any discussion on the website
  * While on the `/topics/discussions/:id` page:
    * I can click a clearly defined `Reply` button
      * So that I can reply to that discussion 
## Read
* As a registered and authenticated user, I should be able to read any reply to any discussion on the website
  * While on the `/topics/discussions` page:
    * I can select any discussion that's been made
      * So that I can view all replies to that post
## Update
* As a registered and authenticated user, I should be able to update any reply that I've made to a discussion on the website
  * While on the `/topics/discussions/:id` page:
    * I can click a clearly defined `Edit Reply` button
      * So that I can update the reply that I have made
## Remove
* As a registered and authenticated user, I should be able to remove any reply that I've made
  * While on the `/topics/discussions/:id` page: 
    * I can click a clearly defined `Remove Reply` button
      * So that I can remove the reply I made
# Saves
## Create
* As a registered and authenticated user, I should be able to save both posts and replies to view later
  * While on either the `/topics/discussions` or the `/topics/discussions/:id` pages:
    * I can click a clearly defined `Bookmark` icon
      * So that I can save the post or reply to view at later time
## Read
* As a registered and authenticated user, I should be able to read saves that I've made across the site
  * While on the `/profile/:id` page:
    * I can click a clearly defined `Bookmarked` button
      * So that I can read any posts or replies that I've saved 
## Remove
* As a registered and authenticated user, I should be able to remove saves that I've made across the site
  * While on the `/profile/:id` page:
    * I can click a clearly defined `Trash bin` icon
      * To remove any previously saved posts or replies
# Courses
## Read
* As a registered and authenticated user, I should be able to read information about any course
  * While on the `/courses` page:
    * I can select any course to view more information about it and the topics inside
# Topics
## Read
* As a registered and authenticated user, I should be able to read information about any topic
  * While on the `/courses/:id` page:
    * I can select any topic in that course to view more information about it and the lessons inside
# Lessons
## Read
* As a registered and authenticated user, I should be able to read information about any lesson
  * While on the `/courses/:id/lessons` page:
    * I can select any lesson in that topic to view more information about it and learn the principles inside
# Questions
## Read
* As a registered and authenticated user, I should be able to read information about all questions in a lesson
  * While on the `/courses/lessons/quiz/:id` page:
    * I can read and learn about the topic / lesson that I've selected