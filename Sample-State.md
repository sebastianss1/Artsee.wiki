```js
{
    entities: {
        users: {
            // There might be different information for each user depending on how the current user has interacted with them
            // 11 is the current user, so will be the only one that might have "email" in their state
            11: {
                id: 11,
                    email: "orca@ocean.com",
                        handle: "totallyawhale",
                            name: "Whale McWhale",
                                avatarImg: "somepath/orca.png",
                                    bio: "Orcas are 'killer whales,' so I belong here and not at Clicker with the dolphins...right?",
                                        joined: "April 2021" // Our backend will send just a month/day string parsed from the `created_at` column rather than a representation of the date object as we won't need
            },
            // The current user might see another user's song without navigating to their profile, in which case they would only see this data
            18: {
                id: 18,
                    handle: "awakeneddruid",
                        name: "Walter Wael",
                            avatarImg: "somepath/walterHeadshot.png"
            },
            // After navigating to latebluemer's profile, they have more details in their state (but NOT email)
            24: {
                id: 24,
                    handle: "latebluemer",
                        name: "latebluemer",
                            avatarImg: "somepath/blue.png",
                                bio: "Always spouting nonsense",
                                    joined: "April 2021"
            },
        },
        songs: {
            31: {
                id: 31,
                    authorId: 18,
                        body: "Fluke, I am your father",
                            liked: true, // boolean indicating if current user is already liking this song can be sent with the song's information from the backend to save needing to iterate through the current user's `likedSongs` array
                                likes: 12, // the count of likers for this song - does not care who they are
                                    createdAt: "2021-04-10T15:13:50.170Z"
            },
            38: {
                id: 38,
                    authorId: 24,
                        body: "My life is too overwhaleming",
                            liked: true,
                                likes: 5,
                                    createdAt: "2021-04-14T10:03:01.130Z"
            },
            39: {
                id: 39,
                    authorId: 18,
                        body: "Whale whale whale, what have we here?",
                            liked: false,
                                likes: 3,
                                    createdAt: "2021-04-19T05:38:05.674Z"
            },
            42: {
                id: 42,
                    authorId: 11,
                        body: "I do a killer whale impression!",
                            liked: false,
                                likes: 1,
                                    createdAt: "2021-05-01T11:31:03.967Z"
            },
            45: {
                id: 45,
                    authorId: 18,
                        body: "You know that feeling when you're just an awakened whale wild-shaped into a seahorse?",
                            liked: false,
                                likes: 0,
                                    createdAt: "2021-05-03T01:33:45.896Z"
            }
        },
        replies: {
            2: {
                id: 2,
                    parentSongId: 38,
                        body: "Nowhere to float but up!",
                            authorId: 11,
                                likes: 1,
                                    createdAt: "2021-05-01T07:28:26.524Z"
            },
            4: {
                id: 4,
                    parentSongId: 38,
                        body: "You have to be your own biggest fin in life!",
                            authorId: 18,
                                likes: 1,
                                    createdAt: "2021-05-03T08:04:05.033Z"
            },
            8: {
                id: 2,
                    parentSongId: 42,
                        body: "You always dive into the role! :)",
                            authorId: 24,
                                likes: 0,
                                    createdAt: "2021-05-04T02:29:07.255Z"
            },
        },
        follows: {
            21: {
                id: 21,
                    followerId: 11,
                        followeeId: 24
            },
            26: {
                id: 26,
                    followerId: 18,
                        followeeId: 11
            },
            27: {
                id: 27,
                    followerId: 24,
                        followeeId: 11
            },
            30: {
                id: 30,
                    followerId: 18,
                        followeeId: 24
            }
        },
    },
    ui: {
        loading: false,
            modal: "signup" // false if no modal is open
    },
    session: {
        currentUserId: 11,
            currentLikes: [11, 18] // we only show the actual likers/liked songs of max one song, reply, or user at a time (and when we have the opportunity to make another request for that information which can populate this array)
    },
    errors: {
        login: ["Whale-p it seems something went wrong"],
            songSubmit: ["There's only enough room for a dwarf sperm whale, not a blue whale! Keep it to 280 characters."]
    }
}

```