```js
{
    entities: {
       messages: {
           1: {
             body: "Hey world what's going on!", 
             author_id: 2,
             channel_id: 1,
           }, 
           2: {
             body: "Not much what about you ¯\_(ツ)_/¯",
             author_id: 4,
             channel_id: 1,
           }
       },
       channels: {
           1: {
             id: 1,
             name: "general",
             server_id: 10
           }, 
           2: {
             id: 2,
             name: "memes",
             server_id: 10
           } 
       },
       serverMembers: {
           2: {
             server_id: 5,
             user_id: 2
           },
           3: {
             server_id: 5,
             user_id: 4 
           },
       },
       servers: {
           5: {
              id: 5,
              name: "Shrugs",
              leader_id: 10
           },
           10: {
              id: 10,
              name: "BananaRama",
              leader_id: 2
           }
       }
       users: {
           2: {
              id: 2
              username: "ScubaSteve" 
           },
           4: {
              id: 4,
              username: "JohnnyDoe"
           }
       }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Invalid username/password"],
        messages: ["Body can't be blank!"],
        servers: ["Only admins can do this!"]
    }, 
    sessions: { currentUserId: 4}
} ```