# Sample State

```js
{
  entities: {
    hungr: {
      1: {
        id: 1,
        body: "<img>",
        text: "textpost1",
        authorId: 11,
        likerIds: [11, 25],
        commentIds: [1,2,3],
      },
      2: {
        id: 2,
        body: "text goes here",
        text: "textpost1",
        authorId: 25,
        likerIds: []
        commentIds: [1,2,3],
      },
      3: {
        id: 3,
        body: "<gif??>",
        text: "textpost1",
        authorId: 11,
        likerIds: [25]
      }
    },
    users: {
      11: {
        id: 11,
        username: "gordon",
        icon: 'https://imgur.//'
        authoredHungrIds: [1, 3],
        authoredComments: [1,2,3],
        likedHungrIds: [1],
        
      },
      25: {
        id: 25,
        username: "guy fieri",
        icon: 'https://imgur.//',
        authoredHungrIds: [2],
        authoredComments: [1,2,3],
        likedHungrIds: [1, 3],
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    hungrForm: ["Hungr body must contain text, image_url, or gif_url"],
  },
  session: { currentUserId: 25 }
}
```
