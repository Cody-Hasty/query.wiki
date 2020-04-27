**users**
| API | HTML | Description |
|----------|:-------------:|------:|
| GET /api/user/:id |  | display one user |
| POST /api/users |  | create a new user |
| DELETE /api/user/:id |  | delete a user |

***

**session**      
| API | HTML | Description |
|----------|:-------------:|------:|
| POST /api/users |  | login |
| DELETE /api/session |  | logout |
       
***

**posts**
| API | HTML | Description |
|----------|:-------------:|------:|
| GET /api/posts |  | show all posts |
| GET /api/posts/:id |  | show one post |
| POST /api/posts |  | create new post |
| PATCH /api/post/:id |  | edit post |
| DELETE /api/post/:id |  | delete post |

***

**comments**
| API | HTML | Description |
|----------|:-------------:|------:|
| GET /api/:post_id/comments |  | show all comments |
| POST /api/:post_id/comments |  | make new comment |
| PATCH /api/:post_id/comments/:id |  | edit comment |
| DELETE /api/:post_id/comments/:id |  | delete comment |

(cannot view only one comment, all show at once - by design)

***

**likes**
| API | HTML | Description |
|----------|:-------------:|------:|
| POST /api/:post_id/likes |  | like a post/comment/answer |
| DELETE /api/:post_id/likes |  | unlike a liked post/comment/answer |
       
***

**shares**
| API | HTML | Description |
|----------|:-------------:|------:|
| POST /api/:post_id/shares |  | create a share |
| DELETE /api/:post_id/shares |  | delete a share |

(I forsee future problems implementing this share functionality to create new posts for the current user. New routes or limitations may need to be added to these shared posts so that the user cannot modify the original post when they repost)