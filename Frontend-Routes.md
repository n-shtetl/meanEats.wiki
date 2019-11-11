These are the components rendered on every page: 

* `Root`
  * `App`
    * `Nav Bar` 
    * `Routes`
    * `Footer`

These are the routes rendered between the `Nav Bar` and `Footer` : 

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/home`
  * `PostIndex`
* `/posts/:postId`
  * `PostIndexItem`
    * `CommentIndex`
      * `CommentIndexItem`
