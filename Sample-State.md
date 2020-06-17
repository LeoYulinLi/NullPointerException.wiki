Some random sample state
```json
{
    "entities": {
        "index": {
            "page": 1,
            "posts": {
                "1": {
                    "id": 1,
                    "title": "Question",
                    "summary": "I have a question",
                    "user_id": 1,
                    "votes": 10,
                    "answers": 2,
                    "tags": ["cat", "javascript"]
                },
                "2": {
                    "id": 2,
                    "title": "How do I do this",
                    "summary": "Here is a thing, I want that thing. How do I get that thing",
                    "user_id": 4,
                    "votes": 2,
                    "answers": 0,
                    "tags": ["yarn", "ruby"]
                }
            }
        },
        "thread": {
            "1": {
                "question": {
                    "revision": 5,
                    "votes": 10
                },
                "answers": {
                    "1": {
                        "revision": 24,
                        "votes": 1
                    },
                    "3": {
                        "revision": 12,
                        "votes": -1
                    }
                },
                "comments": {
                    "1": {
                        "question": true,
                        "revision": 16,
                        "votes": 1
                    },
                    "2": {
                        "answer_id": 12,
                        "revision": 64,
                        "votes": 4
                    }
                },
                "revision_summary": {
                    "5": {
                        "user_id": 1,
                        "datetime": "some time",
                        "title": "Question",
                        "body": "I have a question"
                    },
                    "12": {
                        "user_id": 2,
                        "datetime": "some time",
                        "body": "Wat?"
                    },
                    "16": {
                        "user_id": 8,
                        "datetime": "some time",
                        "body": "What exactly do you mean"
                    },
                    "24": {
                        "user_id": 4,
                        "datetime": "sometime",
                        "body": "I have a solution"
                    },
                    "64": {
                        "user_id": 10,
                        "datetime": "some time",
                        "body": "Why you so mean"
                    }
                }
            }
        },
        "users": {
            "1": {
                "username": "cat"
            },
            "2": {
                "username": "not cat"
            },
            "4": {
                "username": "look at my awsome nyan cat thingy"
            },
            "8": {
                "username": "just another cat"
            },
            "10": {
                "username": "just another cat"
            }
        }
    },
    "session": {
        "user": {
            "username": "cat"
        }
    },
    "ui": {
        "loading": false
    },
    "errors": []
}
```