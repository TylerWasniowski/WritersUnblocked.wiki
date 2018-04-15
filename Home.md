Link to Wiki files: https://bitbucket.org/iothan/project152/wiki/browse/

# A simple application using the [Phoenix Framework](http://phoenixframework.org/)

Tentative project specifications:  
A website, on the landing page, users see 3 options:  
1:  Start a story. User types 5-100 words that begin a story. Story then gets sent to server.  
2:  Append to a story. A randomly selected unfinshed story is sent to user's browser from server.   
    User can append 5-100 more words, but the story length cannot exceed 1050. When story within 50 words of 1000,  
	Is stored as a completed story.  
3:  View finished stories. User presented with a sample list of completed stories (perhaps ordered by most voted or newset)    
    and can "upvote" them.  
	
4 (stretch goal): User's gain "karma" when stories they constributed to are upvoted. This means parts 1 & 2 will have to collect more info,  
    And server will have to manage account info and logging in.
	
Things to think about:
- will need server
- Use a flat local filesystem on server, oposed to a DB?
