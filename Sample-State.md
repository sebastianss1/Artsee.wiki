```js
{
    entities: {
        users: {
            // 3 is the current user, so will be the only one that might have "email" in their state - 
            // there are no profile pages so each user can only view their own details
            3: {
                id: 3,
                email: "sebastian@gmail.com",
                name: "Sebastian Sanchez",
                reason_for_using: "buy art & design",
                budget: "under 2,500",
                joined: "May 2021" // Our backend will send just a month/day string parsed from the `created_at` column rather than a representation of the date object as we won't need
            },
        artworks: {
            77: {
                id: 77,
                title: "Untitled (Anxious Men)",
                year: "2020",
                artist_name: "Rashid Johnson",
                artist_id: "132",
                dimensions: "30 x 30in",
                medium: "oil on canvas",
                category: "painting",
                availability: "for sale",
                price: 1000000,
                condition: "new",
                signature: "signed on back",
                certificate_of_authenticity: true,
                liked: true, // boolean indicating if current user already likes this artwork 
                createdAt: "2021-04-10T15:13:50.170Z"
            },
            96: {
                id: 96,
                title: “Portrait of Casey as a Young Man”,
                year: "2020",
                artist_name: "Lucia Hierro",
                artist_id: "85",
                dimensions: "22 x 22in",
                medium: "felt, foam,  Digital print on brushed suede",
                category: "mixed media",
                availability: "not for sale", // price does not show if not for sale
                certificate_of_authenticity: true,
                liked: true // boolean indicating if current user already likes this artwork 
                createdAt: "2021-04-10T15:13:50.170Z",
                //signed does not show up if the piece is not signed
            108: {
                id: 108,
                title: “Observation”,
                year: "2017",
                artist_name: "Sadie Barnette",
                artist_id: "325",
                dimensions: "24 x 18in",
                medium: "archival pigment print",
                category: "print",
                about: "This work engages as primary source material the 500-page FBI surveillance file kept on her father, Rodney Barnette, who founded the Compton, California, chapter of the Black Panther Party in 1968. In the artist’s hands these repressive documents are reclaimed – splashed with pink spray paint and adorned with crystals – in an intergenerational assertion of the power of the personal as political. ",
                availability: "not for sale" // price does not show if not for sale,
                certificate_of_authenticity: true,
                signature: "certificate of authenticity",
                liked: false,
                createdAt: "2021-04-10T15:13:50.170Z"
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