## Organization for Frontend Components:
Root
App
NavSidebar
NavLinks
CurrentUserBlurb
[ Main Component ]
RightBar
The following routes will be defined in the App Component, and will render the components as the [Main Component] above. The NavSideBar and RightBar components are not rendered for the / or /login routes.

## If not logged in:
* `/`
* * *  `SplashContent`
* * *    `LoginHeader`
* `JoinPrompt`
* `/login`
* `LoginForm` 
Note: We cannot have a shared session form for signup/sign in as they are quite different from each other for Twitter.
Either:
/explore
SearchBar
SongsIndex
SongIndexItem
/users/:userId
ProfileBanner
UserInfo
ProfileTabs
SongsIndex
SongsIndexItem
/songs/:songId
SongDetails
RepliesIndex
ReplyIndexItem
/replies/:replyId
ParentSongDetails
ReplyDetails
RepliesIndex
ReplyIndexItem
/search
SearchBar
ResultsTab
Top (may be "Latest"/"People" instead, which will simply be indexes with index items)
TopSongs
SongIndexItem
People
UserIndexItem
SongsIndex
SongIndexItem
If logged in:
/ (exact)
Redirects to /home
/home
SongForm
SongsIndex
SongIndexItem
Modals:
signup
settings
sing
reply
profileDetails
 Pages 6
Find a Page…
Home
Backend Routes
Frontend Routes
MVP List
Sample State
Schema
Clone this wiki locally
https://github.com/appacademy/2021-02-22-NYC-Lecture-Notes.wiki.git
