## Organization for Frontend Components:
* Root
* * App
* * * NavSidebar
* * * * NavLinks
* * * * CurrentUserBlurb
* * * [ Main Component ]
* * * RightBar

The following routes will be defined in the App Component, and will render the components as the [Main Component] above. The NavSideBar and RightBar components are not rendered for the / or /login routes.

## If not logged in:
* `/`
* *  `ExplorePage`
* * *    `LoginHeader`
* * * `JoinPrompt`
* `/login`
* * `LoginForm` 

## Either:
* `/explore`
* * `SearchBar`
* * `ArtworksIndex`
* * * `ArtworkIndexItem`

* `/users/:userId`
* * `ProfileBanner`
* * `UserInfo`
* * `ArtworkIndex`
* * * `ArtworkIndexItem`

* `/artwork/:artwork_id`
* * `ArtworkDetails`

* `/artist/:artwork_id`
* * `ArtistDetails`

* `/search`
* * `SearchBar`
* * `ResultsTab`

## If logged in:
* `/ (exact)`
* * `Redirects to /home`
* `/home`
* * `ArtworkIndex`
* * `ArtworkIndexItem`

## Modals:
* `signup`
* `settings`

