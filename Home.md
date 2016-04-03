Welcome to the CMPUT404-project-socialdistribution wiki!

Our deployed app is at: http://mighty-cliffs-82717.herokuapp.com

**API SPECIFICATION:**

The following are URIs that can be used:

1- http://mighty-cliffs-82717.herokuapp.com/api/posts
   
   List all public posts on the server
   
   Method: {GET, POST}

2- http://mighty-cliffs-82717.herokuapp.com/api/posts/{POST_ID}
   
   Get a single post with id = {POST_ID}
   
   Method: GET returns a single post, POST inserts a post, PUT insert/updates a post, DELETE deletes the post  

3- http://mighty-cliffs-82717.herokuapp.com/api/author/posts/?id={AUTHENTICATED_AUTHOR}
   
   List all posts that are visible to the currently authenticated user
   
   Method: GET

4- http://mighty-cliffs-82717.herokuapp.com/api/author/{AUTHOR_ID}/posts/?id={AUTHENTICATED_AUTHOR}
   
   List all posts made by {AUTHOR_ID} visible to the currently authenticated user
   
   Method: GET

5- http://mighty-cliffs-82717.herokuapp.com/api/friendrequest
   
   Makes a friend request post
   
   Method: POST

6- http://mighty-cliffs-82717.herokuapp.com/api/authors
   
   Retrieves list of all Authors
   
   Method: GET

7- http://mighty-cliffs-82717.herokuapp.com/api/author/{AUTHOR_ID}
   
   Retrieves the profile information for a specific author. 
   
   Method: GET

8- http://mighty-cliffs-82717.herokuapp.com/friends/{AUTHOR_ID}
   
   Posts all the authors in the list who are friends with the author
   
   Method: {GET,POST}

9- http://mighty-cliffs-82717.herokuapp.com/posts/{POST_ID}/comments
   
   Retrieves comments for a specific POST_ID
   
   Method: {GET, POST}

10- http://mighty-cliffs-82717.herokuapp.com/friends/{FRIEND_ID}/{FRIEND_ID}
    
   Responds if the authors are friends or not
    
   Method: GET


