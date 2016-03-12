authors/tests.py tests the following:
- sets up users
- test local and global relationships, which includes adding/deleting friends, and sending friend requests (following)


posts/tests.py tests the following:
- sets up users and posts
- Tests if a post was created
- Tests if you can get all existing posts 
- Tests if you can get a post by title and verifies if all of its fields are correct
- Tests if you can delete a post
- Tests if you can get all of an author's posts

comments/tests.py tests the following 
- sets up users,posts and comments
- Test to get single comments first
- Tests to get all comments in the database
- Tests to retrieve all comments of a specific post from the database
- Tests to see whether other authors can comment