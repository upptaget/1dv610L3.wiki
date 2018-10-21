# Test Cases

* Username for logging in: test
* Password for logging in: testar

## Test case 1.1 - User with posts logs in
The user gets presented with its saved posts when logged in.

**Pre-condition**: User has saved posts

**Input: **
- User logs in

**Output: **
- A  headline saying “Write new Post-It!” is shown
- A form for adding a new post is shown
- A headline saying “Your Post-Its:” is shown.
- A list of the users posts are shown.

------------



## Test case 1.2 - User without posts logs in
User with no posts gets presented a empty list of posts when logging in.

**Input:**
- User logs in

**Output:**
-  A headline saying “Write new Post-It!” is shown
- A form for adding a new post is shown
- A headline saying “Your Post-Its:” is shown.
- No posts are shown.

------------



## Test case 2.1 - User successfully adds new post
A new post can successfully be added by the user

**Pre-condition**: User is logged in

**Input:**
- Enter “Title” in Title-field
- Enter “Message” in Message-field
- Press “Save-it!” button

**Output:**
- A message saying “Post-It added!” is shown.
- The list of posts is presented, including the new post

------------

## Test case 2.2 - User adds new post without title
Make sure no posts are saved when missing title-field value

**Pre-condition: **User is logged in

**Input:**
- Enter “Message” in Message-field
- Press “Save-it!” button

**Output:**
- A message saying “Title is missing” is shown.

------------

## Test case 2.3 - User adds new post without message
Make sure no posts are saved when missing message-field value

**Pre-condition:** User is logged in

**Input:**
- Enter “Title” in Title-field
- Press “Save-it!” button

**Output:**
- A message saying “Message is missing” is shown.

------------

## Test case 2.4 - User adds new post without any fields filled
Make sure no posts are saved when missing all fields

**Pre-condition: **User is logged in

**Input:**
- Press "Save-it!" button

**Output:**
- A message saying “Title is missing” is shown.

------------


## Test case 3.1 - User successfully adds new shared post
User can successfully save a new post, which is shared with another user.

**Pre-condition**: User is logged in

**Input:**
- Enter “Title” in Title-field
- Enter “Message” in Message-field
- Activate “Share” checkbox 
- Write “test2” in the “User to share with”-field.
- Press “Save-it!” button

**Output:**
- A message saying “Post-It added and shared with test2!” is shown.
- The list of posts is presented, including the new post

------------


## Test case 3.2 - User adds new post to share without writing username
Make sure no posts are saved when user is trying to share a new post without entering user to share with.

**Pre-condition**: User is logged in

**Input:**
- Enter “Title” in Title-field
- Enter “Message” in Message-field
- Activate “Share” checkbox 
- Press “Save-it!” button

**Output:**
- A message saying “ Post could not be added. Write username of the user you want to share the post with!” is shown.

------------


## Test case 3.3 - User adds new post to share writing a non existing username
Make sure no posts are saved when user is trying to share a new post when entering a non existing user to share with

**Pre-condition:** User is logged in

**Input:**
- Enter “Title” in Title-field
- Enter “Message” in Message-field
- Activate “Share” checkbox
- Write “notexistingusername” in the “User to share with”-field.
- Press “Save-it!” button

**Output:**
- A message saying “Post could not be added. No user with that name found!” is shown.

------------

## Test case 4.1 - User deletes a post
User can successfully delete a chosen post.

**Pre-condition: **User is logged in and has saved posts

**Input:**
- Click “Delete”-button on any post in the list of posts

**Output:**
- A message saying “Post was deleted!” is shown.
- An updated list (without the deleted post) of the users posts is shown.

------------


## Test case 5.1 - User successfully edits a post
User can successfully edit a chosen post.

**Pre-condition: **User is logged in and has saved posts

**Input:**
- Click “Edit”-button on any post in the list of posts
- Change text in Title-field to “Updated title”
- Change text in Message-field to “Updated message”
- Click “Save-It” button

**Output:**
- A message saying “Post was edited!” is shown.
- An updated list (with the edited post) of the users posts is shown.

------------


## Test case 5.2 - User edits a post with empty title field
Make sure no post is edited when leaving title-field empty.

**Pre-condition:** User is logged in and has saved posts

**Input**:
- Click “Edit”-button on any post in the list of posts
- Remove all text in Title-field.
- Change text in Message-field to “Updated message”
- Click “Save-It” button

**Output:**
- A message saying “Title is missing!” is shown.

------------


## Test case 5.3 - User edits a post with empty message field
Make sure no post is edited when leaving the message-field empty.

**Pre-condition:** User is logged in and has saved posts

**Input:**
- Click “Edit”-button on any post in the list of posts
- Change text in Title-field to “Updated title”
- Remove all text in the Message-field.
- Click “Save-It” button

**Output:**
- A message saying “Message is missing!” is shown.

------------


## Test case 5.4 - User edits a post to share it
User can successfully share a existing private post with another user

**Input:**
- Click “Edit”-button on any private post in the list of posts
- Activate “Share” checkbox.
- Write “test2” in the “User to share with”-field.
- Click “Save-It” button

**Output:**
- A message saying “Message was edited!” is shown.

------------


## Test case 5.5 - User edits a post to share it with empty user field
Make sure user can not share private note when leaving username-field empty when editing.

**Pre-condition**: User is logged in and has saved posts

**Input:**
- Click “Edit”-button on any post in the list of posts
- Activate “Share” checkbox.
- Click “Save-It” button

**Output:**
- A message saying “Username is missing!” is shown.

------------

## Test case 5.6 - User edits a post to share it with not existing user
Make sure user can not share private note when entering a non-existing username when editing.

**Pre-condition:** User is logged in and has saved posts

**Input:**
- Click “Edit”-button on any post in the list of posts
- Activate “Share” checkbox.
- Write “notexistingusername” in the “User to share with”-field.
- Click “Save-It” button

**Output:**
- A message saying “No user with that name was found!” is shown.

------------

