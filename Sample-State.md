```js
{
  entities: {
    stories: {
      1: {
        id: 1,
        title: 'My Story',
        body: 'This is my story.',
        authorID: 1,
        tagIDs: [1, 2, 3],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
      2: {
        id: 2,
        title: 'Different Story',
        body: 'This is not my story.',
        authorId: 2,
        tagIds: [1, 2, 3],
        imgURL: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    users: {
      1: {
        id: 1,
        username: 'rando_name',
        userStories: [1],
        likedStories: [2]
      },
      2: {
        id: 2,
        username: 'rando_name',
        userStories: '',
        likedStories: ''
      }
    },
    responses: {
      1: {
        id: 1,
        body: 'This is my comment',
        storyId: 1,
        authorId: 1
      }
    },
    follows: {
      1: {
        id: 1,
        followeeID: 2,
        followerID: 1
      }
    },
    claps: {
      1: {
        id: 1,
        userId: 1,
        storyId: 2
      }
    }
    tags: {
      1: {storyId: 1}
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 1 }
}
```