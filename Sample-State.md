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
                liked: true,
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
                availability: "not for sale", // price does not show if not for sale,
                certificate_of_authenticity: true,
                signature: "certificate of authenticity",
                liked: false,
                createdAt: "2021-04-10T15:13:50.170Z"
            },
        artists: {
            132: {
                id: 132,
                name: "Rashid Johnson",
                year: "1977",
                nationality: "American"
                bio: "Rashid Johnson (born 1977) is an American artist who produces conceptual post-black art."
                gallery_name: "Hauser & Wirth" // linked through gallery id
                followed: true // checks if current user follows them
                createdAt: "2021-04-10T15:13:50.170Z"
            85: {
                id: 85,
                name: "Lucia Hierro",
                year: "1987",
                nationality: "Dominican",
                bio: "Lucia Hierro (b. 1987) is a Dominican American conceptual artist born and raised in New York City, Washington Heights/Inwood, and currently based in the South Bronx.",
                gallery_name: "Charlie James Gallery" // linked through gallery id
                followed: true // checks if current user follows them
                createdAt: "2021-04-10T15:13:50.170Z"
            },
            325: {
                id: 325,
                name: "Sadie Barnette",
                year: "1987",
                nationality: "American",
                bio: "Sadie Barnette’s multimedia practice illuminates her own family history as it mirrors a collective history of repression and resistance in the United States.",
                gallery_name: "Jessica Silverman Gallery" // linked through gallery id
                followed: true // checks if current user follows them
                createdAt: "2021-04-10T15:13:50.170Z"
                 },
           },
        galleries: {
            54: {
                id: 54,
                name: "Hauser & Wirth",
                location: "New York" "London" "Los Angeles",
                website_url: "www.hauserwirth.com"
                about: "Hauser & Wirth has built a reputation for its dedication to artists and support of visionary artistic projects worldwide."
                createdAt: "2021-04-10T15:13:50.170Z"
            160: {
                id: 160,
                name: "Charlie James Gallery",
                location: "Los Angeles",
                website_url: "www.cjamesgallery.com",
                about: Charlie James Gallery is known for discovering emerging artists and bringing them to an international audience.",
                createdAt: "2021-04-10T15:13:50.170Z"
            },
            89: {
                id: 89,
                name: "Jessica Silverman Gallery",
                location: "San Francisco",
                website_url: "www.jessicasilvermangallery.com",
                about: Jessica Silverman is a contemporary art gallery with an international reputation for curating compelling exhibitions, building artists’ careers, and collaborating with collectors who are keen on positive provenance.",
                createdAt: "2021-04-10T15:13:50.170Z"
                },
            },
        follows: {
            21: {
                id: 21,
                followerId: 11,
                artist_id: 24  // associated through artist page
            },
            26: {
                id: 26,
                followerId: 3,
                artist_id: 325
            },
            35: {
                id: 25,
                followerId: 24,
                artist_id: 53
            },
            39: {
                id: 39,
                followerId: 18,
                artist_id: 24
                }
            },
          },
    ui: {
        loading: false,
            modal: "signup" // false if no modal is open
         },
    session: {
        currentUserId: 3,
            currentArtitsFollowed: [108, 85]
            currentArtworkLikes: [77, 96]
        },
    errors: {
        login: { 
           ["Oh no! it looks like something went wrong"],
           loginSubmit: ["email or password is invalid"]
        },
        sign_up: {
           ["Oh no! it looks like something went wrong"],
           signUpSubmit: ["email or password is invalid"]
    },
}
