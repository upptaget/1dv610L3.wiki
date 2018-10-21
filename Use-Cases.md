
# Use Cases

## UC1 View posts
**Main scenario**
1. Starts when a user is logged in
2. System provides the users and shared posts to the user.

**Alternate Scenarios**
2a - User has no saved posts
1. System displays no posts.


------------


## UC2 Add new private post
**Main scenario**
1. Starts when a logged in user wants to add a new post.
2. System asks for title and message
3. User provides title and message
4. System saves the post, presents that the post succeeded and updates the list of posts

**Alternate Scenarios**
4a.  Post could not be saved
1. System presents an error message
2. Step 2 in main scenario

------------


## UC3 Add new shared post - Not implemented
**Main scenario**
1. Starts when a logged in user wants to add a new shared post
2. System asks for title, message and username of user to share with
3. User provides title and message and username to share with
4. System saves the post and presents that the shared post succeeded.

**Alternate Scenarios**
3a. User to share with could not be found.
1. System presents an error message
2. Step 2 in main scenario

4a. Post could not be saved
1. System presents an error message
2. Step 2 in main scenario

------------


## UC4 Remove post - Not implemented
**Main scenario**
1. Starts when a logged in user wants to remove a post.
2. System provides delete option
3. User tells system to delete post
4. System deletes the post and presents that the deletion succeeded.
 
## UC5 Edit post - Not implemented
**Main scenario**
1. Starts when a logged in user wants to edit an existing post.
2. System presents pre filled (from chosen post) editable fields for user to edit.
3. User provides edited message and/or title.
4. System saves the edited post and presents that the edit succeeded.

**Alternate Scenarios**
4a. Post could not be edited
1. System presents an error message
2. Step 2 in main scenario

------------