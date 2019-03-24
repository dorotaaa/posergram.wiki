````
{
  entities: {
    users: {
      1:{
        id: 1,
        email: fnamelname@email.com,
        username: "username",
        photo_ids: [1,2,3,4],
        comment_ids: [1,2,3,4],
        liked_photos: [9,30,22],
        profile_bio: "I'm a poser"
        followers: [1,2,3,4],
        following: [1,2,3,4]
      }
    },
    photos: {
      1: {
        id: 1,
        user_id: 23,
        caption: "cheesy photo caption",
        image_url: ""https://randompicturegenerator/1.jpg"",
        liking_users: [1,2,3,4]
      }
    },
    comments: {
      1: {
        id: 1,
        author_id: 521,
        photo_id: 1,
        body: "i'm a comment",
      }
    }
  },

  ui: {
      notifications
  },
  errors: {
    login: ["Incorrect username and/or password"]
  },
  session: { id: 3 }
}
````