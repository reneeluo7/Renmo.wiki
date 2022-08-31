# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Transactions

### Creating Transactions

* As a logged in user, I want to be able to initiate a new transaction.
  * When I'm on the `/pay` page:
    * I can initiate a pay transaction or request transaction to another user by searching their names
      * I can also set the transaction to be public or private.

### Viewing all Transactions

* As a logged in user, I want to be able to view all the transactions I've made.
  * When I'm on the `/u/<currentusername>` page:
    * I can view all the transaction history 
  * When I'm on the `/incomplete` page:
    * I can view all the pending transaction  

### Viewing Other User Public Transactions

* As a logged in user, I want to be able to view other's public transactions and the transactions involved you.
  * When I'm on the `/u/<otherusername>` page:
    * I can view all the other's public transactions and transactions between you.


### Updating a request transaction 

* As a logged in user, I want to be able to edit my request transaction when it is still pending. 
  * When I'm on the `/incomplete` page:
    * I can click "Edit" to change the amount or the note of the request.  

### Deleting Transactions

* As a logged in user, I want to be able to cancel my request transaction when it is still pending. 
  * When I'm on the `/incomplete` page:
    * I can click "Cancel" to cancel the request.  

## Comments

### Create Comments

* As a logged in user, I want to be able to create comments on all completed transactions.
  * When I'm on the `/transaction/:id` page:
    * I can add comments on all my transactions. 
  * When I'm on the `/transaction/:id` page:
    * I can add comments on all other user's public transactions.    

### Viewing all Comments

* As a logged in user, I want to be able to view all the comments on my transactions and other user's transactions.
  * When I'm on the `/transaction/:id` page:
    * I can view all the comments on this transaction 


### Updating a comment

* As a logged in user, I want to be able to edit all comments written by me. 
  * When I'm on the `/transaction/:id` page: 
    * I can click "Edit" to change the content of the comment.  

### Deleting Comments

* As a logged in user, I want to be able to delete all comments written by me. 
  * When I'm on the `/transaction/:id` page: 
    * I can click "delete" to delete the comment. 
## Features to be done in the future
## Likes 
### Viewing Likes

* As a logged in user, I want to be able to view all the how many likes of all transactions.
  * When I'm on the `/u/<currentusername>` page:
    * I can view all the likes of my transactions.
  * When I'm on the `/transaction/:id` page:
    * I can view a specify transaction's likes  

### Updating Like

* As a logged in user, I want to be able to add like to a transactions. 
  * When I'm on the `/transaction/:id` page: 
    * I can click "Heart" to like a transaction.  

### Deleting Like

* As a logged in user, I want to be able to unlike a transaction that I previously liked. 
  * When I'm on the `/transaction/:id` page: 
    * I can click "Heart" to unlike the transaction. 

## Friends
### Viewing Friends

* As a logged in user, I want to be able to view the friends list and their public transaction activities.
  * When I'm on the `/u/<currentusername>` page:
    * I can view my friends' public transaction activities.
  * When I'm on the `/friends` page:
    * I can view my friends list.

### Updating Friends List
* As a logged in user, I want to be able to add friends. 
  * When I'm on the `/search` page: 
    * I can type the letters of username to find the users and click the user to go to the user's profile page to request add friend.

### Remove Friends 
* As a logged in user, I want to be able to remove friends. 
  * When I'm on the `/friends` page: 
    * I can remove a user from my friends list.

## Funds
### Viewing Funds

* As a logged in user, I want to be able to view my account balance.
  * When I'm on the `/u/<currentusername>` page:
    * I can view my balance.
 

### ADD Funds 
* As a logged in user, I want to be able to add funds. 
  * When I'm on the `/funds` page: 
    * I can add balance to my account from bank account or card.

### Withdrawal Funds
* As a logged in user, I want to be able to withdrawal funds. 
  * When I'm on the `/cashout` page: 
    * I can transfer out my balance to back account or card.

 

  



