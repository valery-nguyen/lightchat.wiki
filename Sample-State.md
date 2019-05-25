
```
{
  entities: {
    channels: {
      3: {
        _id: 3,
        host_id: 1,
        name: "JuiceBox + AppAcademy",
        members: [],
        messages: [],
        created_at: "5/16/2019-1800:00:00"
       }
    },
    messages: {
      7: {
        _id: 7,
        channel_id: 3,
        user_id: 5,
        body: “first message here!”,
        created_at: "5/16/2019-1800:00:00"
      },
    }
    users: {
      7: {
        id: 7,
        email: "admin@gmail.com",
        name: “Andy”, 
        channel: [],
        created_at: "5/16/2019-1800:00:00"
      },
    }
  },
  ui: {
    loading: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["Email is invalid"]
  },
  session: { currentUserId: 7 }
}
```