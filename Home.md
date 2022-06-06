# Chatter 

## ARCHITECTURE WIKI

* User can sign up or login
* Database stores and verifies user details
* Interface displays login/sign up page

* Users can create a profile
* Database stores user profile details
* Interface displays profile page 

* Users can post text
* Database stores post data
* Interface displays user post and feed

* User can post pictures via a URL
* Database stores post details
* Interface displays post

* User can edit post
* Database updates new post details
* Interface displays edited post

* User can like and comment post
* Database stores user's liked posts and comments
* Interface displays post likes and comments

* User can view profile
* Interface displays the user's profile and feed

* User can view other user's profiles
* Database provides user info
* Interface displays user profile

* User can edit profile
* Database updates new user info
* Interface displays new profile and feed

* User can add/change profile picture
* Database stores image details
* Interface displays profile with profile picture

* User can follow other users
* Database updates user following

* User can search for users
* Database provides user list
* Interface displays user searched for
 
![Software Architecture](https://user-images.githubusercontent.com/102577630/166474115-31e3da0b-cefc-4c75-ab00-d9a755f71656.png)


![HIGH LEVEL SPRINT 4](https://user-images.githubusercontent.com/102577630/172136631-fd035cbf-8815-4fa5-9395-f331b7b3f589.png)


# DOCUMENTATION WIKI

## USER STORIES

### From Sprint 4
1.	As a logged in user, I can press the “Following” tab in my home page to see the people I am following.
2.	As a logged in user, I can press a picture in a post to enlarge it.   
3.	As a logged in user, I can launch the app without logging in to use it.
4.	As a logged in user, I can press the “Posts” tab in my home page to see my posts and of those I am following.
5.	As a logged in user, I can press the “Followers” tab in my home page to see my followers.
6.	As a logged in user, I can add a picture’s URL to post the picture.
7.	As a logged in user who is following another user, I can press the “unfollow” button on their profile to unfollow them.
8.	As an existing user, I can receive push notifications to see new posts from the users I follow. 
9.	As a logged in user, I can tap and hold my posts to edit it.
10.	As a logged in user, I can tap and hold a post to see versions of the post.

### From Sprint 3:
* As a logged in user, I can type in the search bar to look for other users.
* As a logged in user, I can press other user’s username in the search bar to see their feed.
* As a logged in user, I can add a picture’s URL to post the picture.
* As an existing user, I can login to see my posts and the posts of those I am following.
* As a logged in user of the app, I can press a button to follow another existing user.
* As a logged in user, I can launch the app without logging in to use it.
* As a logged in user, I can press a picture in a post to enlarge it. 
* As a logged in user, I can scroll down to refresh my feed.


### From Sprint 2:
* As a logged in user, I can click on the profile picture icon to edit my profile.
* As a logged in user, I can click the “+” button to create a post.
* As an authorised user, I can log in to view my feed.
* As a logged in user, I can click on the “Post” button to post the text post on my feed.
* As a new user of the app, when signing up I can add a picture to be saved as my profile picture.
* As a logged in user, I can click the ‘Save’ button to save my profile. 
* As a logged in user, I can click my profile picture icon to see my profile.

### From Sprint 1:
* As an authorised person, I can sign-up to get an account.
* As a new user of the app, I want to be able to create an account using my details.
* As an authorised person, I can login to access my account.
* As an authorised user, I should be able to login to the app using only my username and password.
* As an authorised user, I can click on “forget password” to recover my password.

## USER ACCEPTANCE TESTS

### From Sprint 4
1.	Given I am a logged in user, when I press the “Following” tab in my home page I should be to see the people I am following. 
2.	Given I am a logged in user, when I press a picture in a post, I should be able to enlarge it.
3.	Given I am a logged in user, I should be able to launch the app without having to login again.
4.	Given I am a logged in user, when I press the “Posts” tab in my home page I should be able to see my posts and of those 	I am following. 
5.	Given I am a logged in user, when I press the “Followers” tab in my home page I should be able to see my followers.
6.	Given I am a logged in user, when I add a picture’s URL I should be able to post the picture.
7.	Given I am a logged in user following another user, I should be able to press the “unfollow” button on their profile to unfollow them.
8.	Given I am an existing user, when I receive push notifications I should be able to see new posts from the users I follow. 
9.	Given I am a logged in user, when I tap and hold my posts I should be able to edit it.
10.	Given I am a logged in user, when I tap and hold a post I should be able to see versions of the post.

### From Sprint 3:
* Given I am a logged in user, when I type in the search bar I should be able to search for other users.
* Given I am a logged in user, when I press other user’s usernames in the search bar then I should be able to see their feed.
* Given I am a logged in user, when I add a picture’s URL I should be able to post the picture.
* Given I am a existing user, when I login I should be able to see mine and my followees posts on my timeline.
* Given I am a logged in user, when I press the follow button I should be able to follow another existing user.
* Given I am a logged in user, I should be able to launch the app without having to login again.
* Given I am a logged in user, when I press a picture in a post, I should be able to enlarge it.
* Given I am a logged in user, when I scroll down I should be able to refresh my feed.

### From Sprint 2:
* Given I am a logged-in user, when I click on my profile picture icon then I can edit my profile.
* Given I am a logged-in user, when I click the "+" button then I can create a text post.
* Given I am an authorized user when I log in then I can see my feed.
* Given I am a logged-in user, when I click the "Post" button then the text post should be uploaded to my feed.
* Given I am a new user of the app, after signing up, I should be able to put in a profile picture. 
* Given I am a logged-in user of the app, after updating my profile I can press the ‘Save’ button to save my profile.
* Given I am a logged-in user , when I click on my profile picture icon I should be able to see my profile.


### From Sprint 1:

* Given I am an authorized user when I click on "forget password" then I can change my password.
* Given I am a user and know my password when I enter my password then I can log in to the app.