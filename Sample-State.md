```
{
    entities: {
        songs: {
            1: {
                id: 1,
                title: "singing in the rain",
                description: "a great song",
                user_id: 11,
                song_url: /song/url,
                comments: [1]
            },
            ...
        },
        users: {
            1: {
                id: 11,
                username: "kidcudi25",
                name: "Kid Cudi",
                profile_img_url: "/profile/pic"
                location: "San Francisco, CA"
            }
            ...
        },
        comments: {
            1: {
                id: 1,
                body: "this song is dope!",
                song_id: 1,
                author_id: 11
            },
            ...
        },
        playlist: {
            songs: [1,3,5]
        }
    }
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        songForm: ["song title cannot be blank"],
        commentForm: ["body cannot be blank"]
    },
    session: {
        currentUser: {
            id: 57,
            username: "kidcudi25"
        } 
    }
}
```