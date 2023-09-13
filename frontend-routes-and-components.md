* `/`
    * Logged out? Redirect to Sign 
        * `/login`
            * SessionForm
    * If Logged In
        * `/`
            *  Splash
            *  NavBar
            *  MainFeed
                *  PostsForm
                *  PostsIndex
                    *  CommentsIndexItem
                    *  CommentsForm

* `/users/:userId`
    * NavBar
    * Profile Component
    * PostsIndex
    * CommentsIndex
    * FriendsIndex