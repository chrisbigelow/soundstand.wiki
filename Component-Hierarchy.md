### Functional Components
* `Root`
    * `App`
        * `NavBar`
        * `MainPage`
        * `Footer`


### Navbar

* Navbar
    * Components: SessionButtonsController & SessionButtons
    * State: Session

### MainPage

#### Songs

* SongIndexContainer & SongIndex

* Route: /#/dashboard
* State: songs, users
* Components:
     * SongIndexItem
          * State: song[:id], users[:id], ui

* ProfileIndexContainer & SongIndex

* Route: /#/users/:userId
* State: songs, users
* Components:
    * SongIndexItem
        * State: songs[:id], users[:id], ui

* SongShowContainer & SongShow

    * Route: /#/songs/:songId
    * State: songs[:id], users[:id], ui

* SongFormContainer + SongForm

    * Route: /#/songs/new
    * State:errors.songForm

#### Session

* SessionFormContainer + SessionForm
* Route: /#/login and /#/signup
* State: errors.login




