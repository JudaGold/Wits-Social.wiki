# Chatter 

## APP REQUIREMETS:

### Semester 1 (Sprints 1-4):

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

### Semester 2 (Sprint 1):

* Reply to other users posts by clicking on the post- also show ‘replied to’ on the post. 
* User should be able to reply to their own posts.
* Include a Favourites button.
* Combine the message and url text boxes.
* Add tags (hashtags) and be able to search for them.


### Semester 2 (Sprint 2):
* Implement hashtags.
* Show the number of replies on a post.
* Implement the functionality for hyperlinks.
* Change the icon on a post button.
* Fix reply box.
* Image url.

### Semester 2 (Sprint 3):
* Block/ unblock other users. 
* Search for hashtags.
* See all posts of a hashtag when you click on it. 
* Have a favourites tab.

### Semester 2 (Sprint 4):
* Implement blocked lists. 
* Prevent one from seeing a profile if they are blocked.
* Download all the posts you have made to a json/ text file with time, date, likes, following and followers. 
* Download all favourite posts to a separate json/ text file.
* Implement and option to delete a profile.
* User must have an option to post GIFs.
* To upload an image- use a URL/ upload from camera.



# DOCUMENTATION WIKI

## USER STORIES:

### Semester 1 (Sprints 1-4):

* As a logged in user, I can press the “Following” tab in my home page to see the people I am following.
* As a logged in user, I can press a picture in a post to enlarge it.   
* As a logged in user, I can launch the app without logging in to use it.
* As a logged in user, I can press the “Posts” tab in my home page to see my posts and of those I am following.
* As a logged in user, I can press the “Followers” tab in my home page to see my followers.
* As a logged in user, I can add a picture’s URL to post the picture.
* As a logged in user who is following another user, I can press the “unfollow” button on their profile to unfollow them.
* As an existing user, I can receive push notifications to see new posts from the users I follow. 
* As a logged in user, I can tap and hold my posts to edit it.
* As a logged in user, I can tap and hold a post to see versions of the post.
* As a logged in user, I can type in the search bar to look for other users.
* As a logged in user, I can press other user’s username in the search bar to see their feed.
* As a logged in user, I can add a picture’s URL to post the picture.
* As an existing user, I can login to see my posts and the posts of those I am following.
* As a logged in user of the app, I can press a button to follow another existing user.
* As a logged in user, I can launch the app without logging in to use it.
* As a logged in user, I can press a picture in a post to enlarge it. 
* As a logged in user, I can scroll down to refresh my feed.

* As a logged in user, I can click on the profile picture icon to edit my profile.
* As a logged in user, I can click the “+” button to create a post.
* As an authorised user, I can log in to view my feed.
* As a logged in user, I can click on the “Post” button to post the text post on my feed.
* As a new user of the app, when signing up I can add a picture to be saved as my profile picture.
* As a logged in user, I can click the ‘Save’ button to save my profile. 
* As a logged in user, I can click my profile picture icon to see my profile.

* As an authorised person, I can sign-up to get an account.
* As a new user of the app, I want to be able to create an account using my details.
* As an authorised person, I can login to access my account.
* As an authorised user, I should be able to login to the app using only my username and password.
* As an authorised user, I can click on “forget password” to recover my password.

### Semester 2 (Sprint 1):

* As a logged in user, I can see all my replies when I go to my main page.
* As a logged in user, I can see all replies when I click a post.
* As a logged in user, I can reply to a reply when I click on reply.
* As a logged in user, I can reply to a post when I click the post.
* As a logged in user, I can view my favourite posts when I click my “favourites’” button in my bio.
* As a logged in user, I can bookmark a post when I press the ‘favourite’ button.


### Semester 2 (Sprint 2):
* As a logged in user, I can add tags to my post when I use hashtags.
* As a logged in user, I can post an image when I enter the image’s url on my post.
* As a logged in user, I can see the number of posts I have posted when I access a tab.
* As a logged in user, I can post a hyperlink when I create a post.
* As a logged in user, I can see the number of replies to a post when I view the post.
* As a logged in user, I can be redirected to a website when I click on a hyperlink in a post.

### Semester 2 (Sprint 3):
* As a logged in user, I can block other users when I click the ‘block’ button on their profile.
* As a logged in user, I can unblock other users when I click the ‘unblock’ button on their profile.
* As a logged in user, I can see posts with a certain hashtag when I search for that hashtag.
* As a logged in user, I can prevent someone from seeing my profile when I block them.
* As a logged in user, I can see all the posts with hashtag when I click on the hashtag.
* As a logged in user, I can see my favourite posts when I click the favourites tab.

### Semester 2 (Sprint 4):
* As a logged in user, I can upload GIFs from my phone when I click upload GIF.
* As a logged in user, I can upload pictures from my phone when I click upload picture.
* As a logged in user, I can take a picture and post it when I click take picture.
* As a logged in user, I can see my blocked list when I click my blocked list in my bio page.
* As a logged in user, I can download my posts/ followers posts/ following posts/ favourite posts when I click download my information on my bio page.
* As a logged in user, I can delete my user profile when I click delete my user profile.


## USER ACCEPTANCE TESTS:

### Semester 1 (Sprints 1-4):

* Given I am a logged in user, when I press the “Following” tab in my home page I should be to see the people I am following. 
* Given I am a logged in user, when I press a picture in a post, I should be able to enlarge it.
* Given I am a logged in user, I should be able to launch the app without having to login again.
* Given I am a logged in user, when I press the “Posts” tab in my home page I should be able to see my posts and of those 	I am following. 
* Given I am a logged in user, when I press the “Followers” tab in my home page I should be able to see my followers.
* Given I am a logged in user, when I add a picture’s URL I should be able to post the picture.
* Given I am a logged in user following another user, I should be able to press the “unfollow” button on their profile to unfollow them.
* Given I am an existing user, when I receive push notifications I should be able to see new posts from the users I follow. 
* Given I am a logged in user, when I tap and hold my posts I should be able to edit it.
* Given I am a logged in user, when I tap and hold a post I should be able to see versions of the post.

* Given I am a logged in user, when I type in the search bar I should be able to search for other users.
* Given I am a logged in user, when I press other user’s usernames in the search bar then I should be able to see their feed.
* Given I am a logged in user, when I add a picture’s URL I should be able to post the picture.
* Given I am a existing user, when I login I should be able to see mine and my followees posts on my timeline.
* Given I am a logged in user, when I press the follow button I should be able to follow another existing user.
* Given I am a logged in user, I should be able to launch the app without having to login again.
* Given I am a logged in user, when I press a picture in a post, I should be able to enlarge it.
* Given I am a logged in user, when I scroll down I should be able to refresh my feed.

* Given I am a logged-in user, when I click on my profile picture icon then I can edit my profile.
* Given I am a logged-in user, when I click the "+" button then I can create a text post.
* Given I am an authorized user when I log in then I can see my feed.
* Given I am a logged-in user, when I click the "Post" button then the text post should be uploaded to my feed.
* Given I am a new user of the app, after signing up, I should be able to put in a profile picture. 
* Given I am a logged-in user of the app, after updating my profile I can press the ‘Save’ button to save my profile.
* Given I am a logged-in user , when I click on my profile picture icon I should be able to see my profile.

* Given I am an authorized user when I click on "forget password" then I can change my password.
* Given I am a user and know my password when I enter my password then I can log in to the app.

### Semester 2 (Sprint 1):
* Given that I am a logged in user, I should be able to go to the main page to see all my replies.
* Given that I am a logged in user, I should be able to click on a post to see all replies related to the post.
* Given that I am a logged in user, I should be able to click on a reply (post) to reply to it.
* Given that I am a logged in user, I should be able to click on a post to reply to it.
* Given that I am a logged in user, I should be able to click “’my favourites’” button in my bio to view my favourite posts.
* Given that I am a logged in user, I should be able to click ‘favourite’ button to bookmark a post.

### Semester 2 (Sprint 2):
* Given that I am a logged in user, I should be able to use hashtags to tag my posts.
* Given that I am a logged in user, I should be able to enter an image’s url on my post to post an image.
* Given that I am a logged in user, I should be able to access a tab to see the number of posts I have made.
* Given that I am a logged in user, I should be able to create a post to post a hyperlink.
* Given that I am a logged in user, I should be able to view a post to see the number of replies to it.
* Given that I am a logged in user, I should be able to click on a hyperlink post to be redirected to a website.

### Semester 2 (Sprint 3):
* Given that I am a logged in user, I should be able to click a ‘block’ button on another user’s profile to block them.
* Given that I am a logged in user, I should be able to click a ‘unblock’ button on another user’s profile to unblock them.
* Given that I am a logged in user, I should be able to search for a hashtag to see all posts under the hashtag.
* Given that I am a logged in user, I should be able to block another user to prevent them from seeing my profile.
* Given that I am a logged in user, I should be able to click on a hashtag to see all posts with that hashtag.
* Given that I am a logged in user, I should be able to click the favourites tab to see all my favourite posts.

### Semester 2 (Sprint 4):
* Given that I am a logged in user, I should be able to click upload GIF to upload GIFs from my phone.
* Given that I am a logged in user, I should be able to click upload picture to upload picture from my phone.
* Given that I am a logged in user, I should be able to click take picture to take a picture and post it.
* Given that I am a logged in user, I should be able to click my blocked list in my bio page to see my blocked list.
* Given that I am a logged in user, I should be able to click download my information on my bio page to download all my posts/ / followers posts/ following posts/ favourite posts.
* Given that I am a logged in user, I should be able to click delete my user profile to delete my user profile.




