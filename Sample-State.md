```js
{
  entities: {
    stories: {
      1: {
        id: 1,
        title: 'My Story',
        body: 'This is my story.',
        author_id: 1,
        tag_ids: [1, 2, 3],
        imgURL: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
      2: {
        id: 2,
        title: 'Different Story',
        body: 'This is not my story.',
        author_id: 2,
        tag_ids: [1, 2, 3],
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
        story_id: 1,
        author_id: 1
      }
    },
    follows: {
      1: {
        id: 1,
        followee_id: 2,
        follower_id: 1
      }
    },
    claps: {
      1: {
        id: 1,
        user_id: 1,
        story_id: 2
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