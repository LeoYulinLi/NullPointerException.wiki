## 1. Hosting on Heroku (w12d4)
## 2. Auth / User
### 1. Basic Stuff (w12d1)
- signup, login, logout
- demo user
- protected routes 
- basic user profile
- main nav bar styling
### 2. Better Stuff (w13d2)
- reputations
## 3. Post (Questions / Answers)
### 1. Basic Stuff (w12d2)
- post form (create / edit)
    - note: editing is not actually editing, it is create a new revision
- index listing
- thread
    - show posts of both questions and answers
- mark for deletion / direct deletion
    - user cannot delete a thread if there are other content depended on it
    - user cannot delete other people's stuff
### 2. Better Stuff (w12d5)
- allow formatting in body (lib) 
    - code highlighting (lib)
    - markdown (lib)
### 3. Even Better Stuff
- mention
    - notification
- even better formatting
    - editor (WYSIWYG w/ Markdown) (lib)
## 4. Vote (w12d3)
- cast vote
- vote button
- tally
- unvote
## 5. Post Index
### 1. Basic Stuff (w12d3)
- show summary
    - numbers of votes, answers
    - title
    - tags (stub if not time for tags)
    - user
    - time
    - post summary
### 2. Better Stuff (w13d1)
- pagination
- sorted by
- filter
## 6. Tags
### 1. Basic Stuff (w12d3)
- create tag
- edit tag
- show tag
### 2. Stuff?
- delete tag
## 7. Search
### 1. Basic Stuff (w12d3 / w12d4)
- reuse index
- probably using query string
- just use SQL `like` stuff
### 2. Better Stuff (w13d2)
- preview
### 3. Even Better Stuff
- consider `tsvector`
- check if Algolia is allowed (lib)
- by keyword
- by tag
    - should auto complete
- by date
- by answer count
- etc
## 8. Comments
### 1. Basic Stuff (w12d4)
- write / edit
- delete
- vote
- list
## 9. Improved Styling If Needed (w12d4)
- basically a heroku setup and overdue catch up day
## 10. Production README (w13d4)