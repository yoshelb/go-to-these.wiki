# 1.  Reviews/Spots:

## Create Reviews

* As a logged in user I want to be able to create a new review for a new place.
    * When I click create a new review I want to take me to a form to create a review:
        * I want the form to allow me to rate the place and add a comment. From within this form I want to be able to add it to a list.
            * So that I can keep record of places I have been and what I think of them.


## View Reviews

* As a logged in User I want to be able to view all places I have reviewed.
    * When I am on the /myspots page:
        * I want to view all of my reviewed spots.
    * When I am on the /myspots/:id page:
        * I want to view the details of the spot and its review.
            * So that I can keep record of places I have been and what I think of them.


## Update Reviews

* As a logged in User I want to be able to edit reviews.
    * When I am on the /myspots/:id page:
        * I want to be able to update the comment and rating of my review.
            * So that I can update the rating and review of a place based on my experience. 


## Delete Reviews

* As a logged in User I want to be able to delete reviews.
    * When I am on the /myspots/:id page and the /myspots page:
        * I want to be able to delete a place/ review. When I delete a review it will remove it from my places. 
            * So that I can remove reviews/places when they are no longer relevant to me. 


***

# 2.  Lists:

## Create a List

* As a logged in user I want to be able to create a new review list of places.
    * When I am at "/" or "/mylists" I want to create a new list of places:
        * I want to be able to select places I have reviewed and add them to new lists. 
            * So that I can organize places I have been into categories that are specific to me.


## View Lists

* As a logged in User I want to be able to view all lists and share those lists with people.
    * When I am on the "/" page:
        * I want to see a preview of my lists.
           * so that I can see a preview of my newest lists.
    * When I am on the /lists:
        * I want to view all lists I have created.
           * so that I can see an overview of all of my lists and find them easily

    * When I am on the /lists/:listid:
        * I want to view all spots in that list.
            * So that I can keep record of places I have been and what I think of them.


## Update Lists

* As a logged in User I want to be able to edit lists.
    * When I am on the /lists/:listid page:
        * I want to be able to update the title and description of my list.
            * So that I can change the title and description as I want.
        * I want to be able to update the spots on the list. I want to add spots and delete spots from my list
            * So that I can update the list as I would like it to be. 
            
## Delete Reviews

* As a logged in User I want to be able to delete a list.
    * When I am on the /lists page: 
        * I want to be able to delete a list. 
            * So that I can remove a list when they it is no longer relevant to me. 
     




***


# Search:

* As a User I want to be able to find places so that I can keep them in reviews and lists. 


***

# 3.  Friends:

## Create a Friend

* As a logged in user I want to be able to create a friend.
    * When I am at "/": 
        * I want to be able to search for a friend and then submit a friend request.
        * I want to be able to accept friend requests from other people. 
            * So that I can see friends lists and share lists with them.


## View Friends

* As a logged in User I want to be able to view all of my friends.
    * When I am on the "/" page:
        * I want to see all of my friends.
           * so that I can see all of the people I know who have lists on the website.
    * When I am on the /friends/:friendId:
        * I want to view all lists that my friend has created that are available to view by friends.
           * so that I can discover new places through my friends lists of recommendations. 

   



            
## Delete Friends

* As a logged in User I want to be able to remove a friend.
    * When I am on the /friends page: 
        * I want to be able to remove a friend from my friend's list. 
            * So that I can remove a friend when they are no longer relevant to me. 



***
***

# Bonus: AWS and Map in Details


# Add Images to Reviews:

## Create Review Image

* As a logged in user I want to be able to upload an image to a review / spot.
    * When I'm on the page /myspots/:spotId: 
        * I want to be able to add a new photo to a spot / review. 
            * So that I can keep remember the experience I had at that place.


## View Review Image

* As a logged in User I want to be able to view all places I have reviewed.
    * When I am on the /myspots/:spotId page:
        * I want to view all of my spot images.
    * When I am on the "/" and "/myspots" pages:
        * I want to view a preview image 
            * So that I can be better reminded of which place it is. 



## Delete Images

* As a logged in User I want to be able to delete Images for a spot/review.
    * When I am on the /myspots/:id page:
        * I want to be able to delete an image. 
            * So that I can remove images when they are no longer relevant to me. 


# Google Maps map;
* As a logged in user I would like to be able to see all my spots in a list on a map.
    * When I am on the /myspots/:id page:
       * I want to be able to see a dynamic map of the spots on my list.
          * So that I can see where each spot is in relationshop to one another. 




Inherit: Users
As a New User I want to be able to create an account so that I can use the service provided and save my data for future sessions.
As a Existing User I want to input my credentials so that I can access my existing account. I also want to be able to access my information and edit/delete my account to keep my information accurate and consistent.
As a Logged in User I want to leave my session, so that I can not be logged in anymore