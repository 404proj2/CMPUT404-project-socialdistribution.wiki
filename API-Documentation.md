#API

All calls are prefixed by: http://mighty-cliffs-82717.herokuapp.com/api

###/friends/{AUTHOR_ID1}/{AUTHOR_ID2}

Returns 200 OK and response json

**GET**

Asks if {AUTHOR_ID1} and {AUTHOR_ID2} are friends

Responds with:

    {	
        "query":"friends",
        "authors":[
            "4dea975e-79c7-4b7c-b867-e8a3ef18df7e", #this is {AUTHOR_ID1}
            "2d96fd81-9a55-4215-a412-2d0b185a22c5"	#this is {AUTHOR_ID2}
        ],
        # boolean true or false
        "friends": true
    }



###/friends/{AUTHOR_ID}

Returns 200 OK if author is found, 404 Not Found if author doesn't exist.

**GET**

Returns an array of uuids of friends of {AUTHOR_ID}

Responds with:

    {
	    "query":"friends",
	    "authors":[
		    "de305d54-75b4-431b-adb2-eb6b9e546013",
		    "ae345d54-75b4-431b-adb2-fb6b9e547891"
	    ]
    }


**POST**

Asks if anyone in the list is a friend with {AUTHOR_ID}

Request:

    {
        "query":"friends",
        "author":"2e7fa60e-f1af-44b7-850b-829c4c60acfa",
        "authors": [
            "575de5c5-379d-4b13-8571-7d44a8719faa",
            "e8bec7a4-1480-4c1c-9900-099d3e5e6258",
            "5128eec2-e3a7-44bc-9dee-b57648251fee"
        ]
    }

Responds with the list of author ids who are friends with {AUTHOR_ID}:

    {
        "query": "friends",
        "authors": [
            "575de5c5-379d-4b13-8571-7d44a8719faa"
        ]
    }



###/author/posts/?id={AUTHOR_ID}

Returns 200 OK

**GET**

Returns posts visible to currently authenticated user. {AUTHOR_ID} is the id of the author who is currently authenticated.

    {
        "count": number of posts,
        "size": page size,
        "query": "posts",
        "next": url to next page, empty string if there isn't a next page,
        "previous": url to previous page, empty is isn't one,
        "posts": [
            {
                "comments": [
                    {
                        "author": {
                            "id": "508b176c-fb72-4dc6-9cc4-4046a49bab8b",
                            "host": "http://test.herokuapp.com/",
                            "displayName": "bob",
                            "url": "http://test.herokuapp.com/author/508b176c-fb72-4dc6-9cc4-4046a49bab8b"
                        },
                        "comment": "comment text",
                        "contentType": "text/plain",
                        "id": "da105441-ba80-42c2-a786-95dd9ce0c18a",
                        "published": "2016-03-30T21:58:39.849Z"
                    }
                ],
                "title": "another post",
                "source": "https://mighty-cliffs-82717.herokuapp.com/api/posts/afdb343b-cfb4-43d5-a3f0-33198398575b",
                "origin": "https://mighty-cliffs-82717.herokuapp.com/api/posts/afdb343b-cfb4-43d5-a3f0-33198398575b",
                "description": "",
                "contentType": "text/plain",
                "content": "post content",
                "author": {
                    "id": "e8bec7a4-1480-4c1c-9900-099d3e5e6258",
                    "host": "https://mighty-cliffs-82717.herokuapp.com/",
                    "displayName": "jill",
                    "url": "https://mighty-cliffs-82717.herokuapp.com/e8bec7a4-1480-4c1c-9900-099d3e5e6258",
                    "github": "https://github.com/jill"
                },
                "published": "2016-03-11T22:57:59.017206Z",
                "id": "afdb343b-cfb4-43d5-a3f0-33198398575b",
                "visibility": "PUBLIC"
            }

        ]
    }



###/author/{AUTHOR_ID1}/posts/?id={AUTHOR_ID2}

**GET**

Returns all posts made by {AUTHOR_ID1} visible to user {AUTHOR_ID2}

Returns 200 OK

Example:

/author/e8bec7a4-1480-4c1c-9900-099d3e5e6258/posts/?id={AUTHOR_ID2}

Responds with:

    {
        "next": url to next page, empty if no next,
        "count": number of posts,
        "size": page size,
        "previous": url to previous page, empty if no previous,
        "query": "posts",
        "posts": [
            {
                "comments": [
                    {
                        "author": {
                            "id": "508b176c-fb72-4dc6-9cc4-4046a49bab8b",
                            "host": "http://test.herokuapp.com/",
                            "displayName": "bob",
                            "url": "http://test.herokuapp.com/author/508b176c-fb72-4dc6-9cc4-4046a49bab8b"
                        },
                        "comment": "comment text",
                        "contentType": "text/plain",
                        "id": "da105441-ba80-42c2-a786-95dd9ce0c18a",
                        "published": "2016-03-30T21:58:39.849Z"
                    }
                ],
                "title": "another post",
                "source": "https://mighty-cliffs-82717.herokuapp.com/api/posts/afdb343b-cfb4-43d5-a3f0-33198398575b",
                "origin": "https://mighty-cliffs-82717.herokuapp.com/api/posts/afdb343b-cfb4-43d5-a3f0-33198398575b",
                "description": "",
                "contentType": "text/plain",
                "content": "post content",
                "author": {
                    "id": "e8bec7a4-1480-4c1c-9900-099d3e5e6258",
                    "host": "https://mighty-cliffs-82717.herokuapp.com/",
                    "displayName": "jill",
                    "url": "https://mighty-cliffs-82717.herokuapp.com/e8bec7a4-1480-4c1c-9900-099d3e5e6258",
                    "github": "https://github.com/jill"
                },
                "published": "2016-03-11T22:57:59.017206Z",
                "id": "afdb343b-cfb4-43d5-a3f0-33198398575b",
                "visibility": "PUBLIC"
            }
        ]
    }



###/author/{AUTHOR_ID}

**GET**

Returns information about an author's profile 

Returns 200 OK if author exists

    {
        "id": "2e7fa60e-f1af-44b7-850b-829c4c60acfa",
        "host": "https://mighty-cliffs-82717.herokuapp.com/",
        "displayName": "jill",
        "url": "https://mighty-cliffs-82717.herokuapp.com/author/2e7fa60e-f1af-44b7-850b-829c4c60acfa/",
        "friends": [
            {
                "id": "575de5c5-379d-4b13-8571-7d44a8719faa",
                "host": "http://test.herokuapp.com/",
                "displayName": "bob",
                "url": "http://ditto-test.herokuapp.com/author/575de5c5-379d-4b13-8571-7d44a8719faa"
            }
        ]
    }



###/posts/{POST_ID}/comments/

Returns the comments on a post with id {POST_ID}

**GET**

Returns a 200 OK on success

    {
        "count": the number of comments,
        "size": page size,
        "query": "comments",
        "comments": [
            {
                "author": {
                    "id": "8589f417-b4a0-4995-ac4d-b040e914fa02",
                    "host": "https://mighty-cliffs-82717.herokuapp.com/",
                    "displayName": "bob",
                    "url": "https://mighty-cliffs-82717.herokuapp.com/author/8589f417-b4a0-4995-ac4d-b040e914fa02",
                    "github": "https://github.com/bob"
                },
                "comment": "comment text",
                "contentType": "text/plain",
                "id": "1d632392-c0d5-4531-aae6-03bf905dd0af",
                "published": "2016-03-29T22:37:01.196Z"
            }
        ]
    }

**POST**

Inserts a comment

Request:

    {
        "author": {
            "id": "9251028c-71d2-45d1-98c6-d71b347148a3",
            "host": "https://mighty-cliffs-82717.herokuapp.com/",
            "displayName": "bob",
            "url": "https://mighty-cliffs-82717.herokuapp.com/author/9251028c-71d2-45d1-98c6-d71b347148a3",
            "github": "https://github.com/bob"
        },
        "comment":"Sick Olde English",
        "contentType":"text/plain",
        "published":"2015-03-09T13:07:04+00:00",
        "id":"de305d54-75b4-431b-adb2-eb6b9e546013"
    }

Returns:

On success:

    HTTP 201 Created

Failure:

    HTTP 400 Bad Request



###/posts/{POST_ID}
**GET**

Returns a single post and 200 OK if found. 404 Not Found if post doesn't exist.

    {
        "post": {
            "comments": [
                {
                    "author": {
                        "id": "508b176c-fb72-4dc6-9cc4-4046a49bab8b",
                        "host": "http://test.herokuapp.com/",
                        "displayName": "bob",
                        "url": "http://test.herokuapp.com/author/508b176c-fb72-4dc6-9cc4-4046a49bab8b"
                    },
                    "comment": "comment text",
                    "contentType": "text/plain",
                    "id": "da105441-ba80-42c2-a786-95dd9ce0c18a",
                    "published": "2016-03-30T21:58:39.849Z"
                }
            ],
            "title": "another post",
            "source": "https://mighty-cliffs-82717.herokuapp.com/api/posts/afdb343b-cfb4-43d5-a3f0-33198398575b",
            "origin": "https://mighty-cliffs-82717.herokuapp.com/api/posts/afdb343b-cfb4-43d5-a3f0-33198398575b",
            "description": "",
            "contentType": "text/plain",
            "content": "post content",
            "author": {
                "id": "e8bec7a4-1480-4c1c-9900-099d3e5e6258",
                "host": "https://mighty-cliffs-82717.herokuapp.com/",
                "displayName": "jill",
                "url": "https://mighty-cliffs-82717.herokuapp.com/e8bec7a4-1480-4c1c-9900-099d3e5e6258",
                "github": "https://github.com/jill"
            },
            "published": "2016-03-11T22:57:59.017206Z",
            "id": "afdb343b-cfb4-43d5-a3f0-33198398575b",
            "visibility": "PUBLIC"
        }
    }


**PUT**


Inserts or updates a post

Request:

    {
        "comments": [
            {
                "author": {
                    "id": "508b176c-fb72-4dc6-9cc4-4046a49bab8b",
                    "host": "http://test.herokuapp.com/",
                    "displayName": "bob",
                    "url": "http://test.herokuapp.com/author/508b176c-fb72-4dc6-9cc4-4046a49bab8b"
                },
                "comment": "comment text",
                "contentType": "text/plain",
                "id": "da105441-ba80-42c2-a786-95dd9ce0c18a",
                "published": "2016-03-30T21:58:39.849Z"
            }
        ],
        "title": "another post",
        "source": "https://mighty-cliffs-82717.herokuapp.com/api/posts/afdb343b-cfb4-43d5-a3f0-33198398575b",
        "origin": "https://mighty-cliffs-82717.herokuapp.com/api/posts/afdb343b-cfb4-43d5-a3f0-33198398575b",
        "description": "",
        "contentType": "text/plain",
        "content": "post content",
        "author": {
            "id": "e8bec7a4-1480-4c1c-9900-099d3e5e6258",
            "host": "https://mighty-cliffs-82717.herokuapp.com/",
            "displayName": "jill",
            "url": "https://mighty-cliffs-82717.herokuapp.com/e8bec7a4-1480-4c1c-9900-099d3e5e6258",
            "github": "https://github.com/jill"
        },
        "published": "2016-03-11T22:57:59.017206Z",
        "id": "afdb343b-cfb4-43d5-a3f0-33198398575b",
        "visibility": "PUBLIC"
    }

Returns same json as request and 200 OK on success. 


**DELETE**

Returns 200 OK on success.



###/posts

**GET**

Lists all public posts on the server.

    {
        "next": url to next page, empty if no next,
        "count": number of posts,
        "size": page size,
        "previous": url to previous page, empty if no previous,
        "query": "posts",
        "posts": [
            {
                "comments": [
                    {
                        "author": {
                            "id": "508b176c-fb72-4dc6-9cc4-4046a49bab8b",
                            "host": "http://test.herokuapp.com/",
                            "displayName": "bob",
                            "url": "http://test.herokuapp.com/author/508b176c-fb72-4dc6-9cc4-4046a49bab8b"
                        },
                        "comment": "comment text",
                        "contentType": "text/plain",
                        "id": "da105441-ba80-42c2-a786-95dd9ce0c18a",
                        "published": "2016-03-30T21:58:39.849Z"
                    }
                ],
                "title": "another post",
                "source": "https://mighty-cliffs-82717.herokuapp.com/api/posts/afdb343b-cfb4-43d5-a3f0-33198398575b",
                "origin": "https://mighty-cliffs-82717.herokuapp.com/api/posts/afdb343b-cfb4-43d5-a3f0-33198398575b",
                "description": "",
                "contentType": "text/plain",
                "content": "post content",
                "author": {
                    "id": "e8bec7a4-1480-4c1c-9900-099d3e5e6258",
                    "host": "https://mighty-cliffs-82717.herokuapp.com/",
                    "displayName": "jill",
                    "url": "https://mighty-cliffs-82717.herokuapp.com/e8bec7a4-1480-4c1c-9900-099d3e5e6258",
                    "github": "https://github.com/jill"
                },
                "published": "2016-03-11T22:57:59.017206Z",
                "id": "afdb343b-cfb4-43d5-a3f0-33198398575b",
                "visibility": "PUBLIC"
            }
        ]
    }


**POST**

Inserts a new post.

Request:

    {
        "comments": [],
        "title": "Cat Post",
        "description": "",
        "contentType": "text/plain",
        "content": "cats r the best",
        "author": "2e7fa60e-f1af-44b7-850b-829c4c60acfa",
        "visibility": "PUBLIC",
        "categories":""
    }

On success: 201 Created

Failure: 400 Bad Request



###/friendrequest

**POST**

Makes a friend request. The "author" in the request is adding the user "friend".

Request:

    {
        "query":"friendrequest",
        "author": {
            "id":"de305d54-75b4-431b-adb2-eb6b9e546013",
            "host":"http://test.herokuapp.com",
            "displayName":"Arnold"
        },
        "friend": {
            "id":"de305d54-75b4-431b-adb2-eb6b9e637281",
            "host":"http://mighty-cliffs-82717.herokuapp.com",
            "displayName":"bob",
            "url":"http://mighty-cliffs-82717.herokuapp.com/author/de305d54-75b4-431b-adb2-eb6b9e637281"
        }
    }

On success:

200 OK

Failure:

400 Bad Request



###/authors/

**GET**

Returns all local authors on the server and 200 OK

    {
        "authors": [
            {
                "id": "4dea975e-79c7-4b7c-b867-e8a3ef18df7e",
                "host": "https://mighty-cliffs-82717.herokuapp.com/",
                "displayName": "testing",
                "url": "https://mighty-cliffs-82717.herokuapp.com/author/4dea975e-79c7-4b7c-b867-e8a3ef18df7e"
            },
            {
                "id": "2d96fd81-9a55-4215-a412-2d0b185a22c5",
                "host": "https://mighty-cliffs-82717.herokuapp.com/",
                "displayName": "test2",
                "url": "https://mighty-cliffs-82717.herokuapp.com/author/2d96fd81-9a55-4215-a412-2d0b185a22c5"
            }
        ]
    }