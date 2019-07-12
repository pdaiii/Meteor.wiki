```js
{
  entities: {
    stories: {
      1: {
        id: 1,
        title: 'My Story',
        body: 'This is my story.',
        authorId: 1,
        image: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        response_ids: [1],
        created_at: "2019-07-09T05:44:51.952Z"
      },
      2: {
        id: 2,
        title: 'Different Story',
        body: 'This is not my story.',
        authorId: 2,
        image: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        response_ids: [],
        created_at: "2019-07-09T05:48:26.728Z"
      }
    },
    users: {
      1: {
        id: 1,
        username: 'guest user'
      },
      2: {
        id: 2,
        username: 'rando_nam'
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
        userId: 2,
        followerId: 1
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
      1: {
        description: 'Politics',
        storyId: 1
      },
      2: {
        description: 'Sports',
        storyId: 2
      }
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