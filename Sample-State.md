```
{
    entities: {
        songs: {
            1: {
                id: 1,
                title: "singing in the rain",
                user_id: 11,
                song_url: /song/url
            },
            ...
        },
        users: {
            1: {
                id: 11,
                username: "kid cudi",
                img_url: "/profile/pic"
            }
            ...
        },
        comments: {
            1: {
                id: 1,
                comment: "this song is dope!",
                author_id: 11
            },
            ...
        }
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        songForm: ["song title cannot be blank"],
    },
    session: {
        id: 57,
        username: "kid cudi",
        img_url: "profile/pic"
    }
}
```