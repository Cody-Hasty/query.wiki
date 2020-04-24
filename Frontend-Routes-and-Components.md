Frontend:
    Components:
        App
            NavBar
            Root --> rendered through the routes below by the App component
            Footer
            
    /
        Homepage

    /login
        SessionForm

    /signup
        SessionForm

    /frontpage
        PostIndex
            PostIndexItem

    /users/:user_id
        ProfileComponent
        PostIndex
            PostIndexItem

    /posts/new
        PostForm

    /posts/:post_id
        PostShow

    /posts/:post_id/edit
        PostForm