
 # Reviews (for a place)- CRUD

* Users should be able to view all of their saved reviews but not reviews of other users. 

* Users should be able to add a review.

* Users should be able to update their review.

* Users should be able to delete their review.

```
   
 Required:
      - ID
      - place_id 
      - user_id
      - good (boolean if it's a thumbs up or down)

    Optional:
      - note
      

   Accesses:
      - Users
```


 # Lists - CRUD

* Users should be able to view all of their lists of places. 

* Users should be able to create a new list of places.

* Users should be able to update their lists.

* Users should be able to delete their lists.



```
   
 Required:
      - ID
      - name (list title)
      - place_id 
      - user_id
  

    Optional:
      - description 
      - friends_view (defaults to false, can set true to allow friends to view)

      
   Accesses:
      - Places
      - Users
```

 # Search

* Users should be able to search for a place they've been via the google places API 



# IMAGES - CRUD

* Users should be able to view all of their Review Images. 

* Users should be able to create a new Review Images.

* Users should be able to update Review Images.

* Users should be able to delete their Images.

```
   
 Required:
      - ID
      - review_id
      - place_id 
      - user_id
      - img_link

      
   Accesses:
      - Places
      - Reviews
      - Users
```




# Friends - CRD

* Users should be able to add a friend. 

* Users should be able to view all of their Friends public lists. 

* Users should be able remove a friend.

* Users should be able to see all of their friends.








## Bonuses: 

## AWS image upload

Users should be able to upload and store an image instead of a link

## Google Maps Api 

Add a map feature inside of list details 

## Add filter to lists

*Users should be able to search for a list by category or location 




