# **Front End Routes**

Our components are organized as follows:

* `Root`
* * `App`
* * * `NavBar`
* * * (main component goes here)
* * * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
* * `Splash`
* * `SessionForm(signup)`
* * `SessionForm(login)`
* * `StoryIndex`
* * * `StoryIndexItem`
* `/users/:userId`
* * `ProfileComponent`
* * `StoryIndex`
* * * `StoryIndexItem`
* `/stories/new`
* * `StoryForm`
* `/stories/:storyId`
* * `StoryShow`
* `/stories/:storyId/edit`
* * `StoryForm`