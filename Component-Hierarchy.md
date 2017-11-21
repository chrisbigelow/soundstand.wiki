### Functional Components
* `Root`
    * `App`
        * `NavBar`
        * `MainPage`
        * `Footer`


### Navbar

* `Navbar`
    * Components: `SessionButtonsController` & `SessionButtons`
    * State: `Session`

**Note:** All other components are rendered inside of `MainPage`.

### Songs

* `SongIndexContainer` & `SongIndex`
    * **Route:** `/#/dashboard`
    * **State:** `songs`, `users`
    * **Components:**
        * `SongIndexItem`
            * **State:** `song[:id], users[:id], ui`

* `UserPageContainer` & `UserPage`
    * **Route:** `/#/users/:userId`
    * **State:** `songs, users`
    * **Components:**
        * `SongIndexItem`
            * **State:** `songs[:id], users[:id], ui`

* `SongContainer` & `Song`
    * **Route:** `/#/songs/:songId`
    * **State:** `songs[:id], users[:id], ui`
    * **Components:**
        * `SongInfo`
            * **State:** `songs[:id]`
        * `User`
            * **State:** `users`
        * `CommentIndex`
            * **State:** `songs[:id].comment_ids`
        * `CommentItem`
            * **State:** `comments[:id]`
        * `CommentForm`
            * **State:** `errors.commentForm`

* `SongFormContainer` & `SongForm`
    * **Route:** `/#/songs/new`
    * **State:** `errors.songForm`

#### Session

* `SessionFormContainer` & `SessionForm`
    * **Route:** `/#/login` and `/#/signup`
    * **State:** `errors.login`




