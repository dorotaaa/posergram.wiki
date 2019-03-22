````{
  entities: {
    users: {
      1:{
        id: 1,
        email: fnamelname@email.com,
        username: "username",
        post_ids: [1,2,3,4],
        comment_ids: [1,2,3,4],
        liked_posts: [9,30,22],
        liked_comments: [7,3,15],
        profile_bio: "I'm a poser"
        followers: [1,2,3,4],
        following: [1,2,3,4]
      }
    }
    user_posts: {
      1: {
        id: 1,
        user_id: 2,
        caption: "cheesy photo caption",
        liking_users: [1,2,3,4],
        comment_ids: [1,2,3,4],
        photo_ids: [1,2,3,4,5,6,7,8,9,10]
      }
    }
    photos: {
      1: {
        id: 1,
        post_id: 1,
        image_url: ""https://randompicturegenerator/1.jpg"",
        liking_users: [1,2,3,4]
      }
    }
    comments: {
      1: {
        id: 1,
        author_id: 521,
        photo_id: 1,
        body: "i'm a comment",
      }
    }
  }
}
   commentAuthor: {
      1: {
         id: 1,
         username: posername  
          }
    },
    follows: {
      1: {
        id: 1,
        user_id: 2,
        followed_id: 1    
      }         
    }
  },
  ui: {

  },
  errors: {
    login: ["Incorrect username and/or password"]
  },
  session: { id: 3 }
}````