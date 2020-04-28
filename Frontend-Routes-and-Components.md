
Component Structure:
* `Root`
  * `App`
    * `NavBar`
    * `Main`
    * `Sidebar`

The following routes are rendered through the `App` component  
          
* `/`
  * `Homepage`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/frontpage`
  * `PostIndex`
    * `PostIndexItem`

* `/profile/:user_id`
  * `ProfileComponent`
  * `PostIndex`
    * `PostIndexItem`

* `/posts/new`
  * `PostForm`

* `/posts/:post_id`
  * `PostShow`

* `/posts/:post_id/edit`
  * `PostForm`