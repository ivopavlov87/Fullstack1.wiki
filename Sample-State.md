```JS
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "ipavlov",
        email: "ipavlov@email.com",
        bio: "Just a city boy, born and raised in South Detroit, he took the midnight train, going anywhere."
      },
      2: {
        id: 2,
        username: "rmohr",
        email: "rmohr@email.com",
        bio: "Just a small town girl, living in a lonely world, she took the midnight train, going anywhere."
      },
      3: {
        id: 3,
        username: "jbridon",
        name: "jbridon@email.com",
        bio: "Doesn't stop believing. Living just to find emotion."
      }
    },
    posts: {
      1: {
        id: 1,
        userId: 1,
        body: "A singer in a smoky room. A smell of wine and cheap perfume"
      },
      2: {
        id: 2,
        userId: 2,
        body: "Street lights!"
      },
      3: {
        id: 3,
        userId: 3,
        body: "Hiding somewhere in the night!"
      }
      4: {
        id: 4,
        userId: 1,
        body: "Max is the best dog ever!"
      }
    },
    likes: {
      1: {
        id: 1,
        userId: 1,
        postId: 2
      },
      2: {
        id: 2,
        userId: 2,
        postId: 1
      }
    },
    followings: {
      1: {
        id: 1,
        followerId: 1,
        followedId: 2
      },
      2: {
        id: 2,
        followerId: 2,
        followedId: 1
      }
      3: {
        id: 3,
        followerId: 1,
        followedId: 3
      }
    },
    comments: {
      1: {
        id: 1,
        userId: 2,
        postId: 1,
        body: "For a smile they can share the night."
      },
      2: {
        id: 2,
        userId: 1,
        postId: 2,
        body: "People!"
      },
      3: {
        id: 3,
        userId: 3,
        postId: 4,
        body: "He is just the sweetest dog ever!"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post image URL cannot be blank"],
  },
  session: { currentUserId: 1 }
};

```