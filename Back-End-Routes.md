## Users
- `/api/users` `GET` - user index
- `/api/users/:id` `GET` - user profile
- `/api/users/:id` `PATCH` - edit user profile
- `/api/users` `POST` - create user / sign up

## Sessions
- `/api/sessions` `POST` - login
- `/api/sessions` `DELETE` - logout on all devices
- `/api/sessions/:token` `DELETE` - logout

## Questions
- `/api/questions` `GET` - list all questions
- `/api/questions` `POST` - create new question
- `/api/questions/:id` `GET` - get a thread
- `/api/questions/:id` `PATCH` - edit a question
- `/api/questions/:id` `DELETE` - delete a question

## Answers
- `/api/questions/:id/answers` `GET` - get all answers to a question
- `/api/questions/:id/answers` `POST` - answer a question
- `/api/questions/:qid/answers/:id` `GET` - get an answer (probably not needed)
- `/api/questions/:qid/answers/:id` `PATCH` - edit an answer
- `/api/questions/:qid/answers/:id` `DELETE` - delete an anser

## Comment
- `/api/questions/:id/comments` `GET` - get all comments of a question
- `/api/questions/:qid/answers/:aid/comments` `GET` - get all comments of an ansers
- `/api/comments/:id/` `PATCH` - edit an comment
- `/api/comments/:id/` `DELETE` - delete an comment

## Vote
- `/api/vote/` `POST` - cast a vote on something
    - expect body of type `{ type: "question" | "answer" | "comment", target_id: number, value: number }`

## Tag
- `/api/tags/` `GET` - get all tags
- `/api/tags/:tag_name` `GET` - get details of tag
- `/api/questions/:id/tags` `GET` - get all tags of a question