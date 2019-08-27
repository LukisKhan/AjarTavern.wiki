```
{
  entities: {
    users: {
      1: {
        username: LukeP,
        email: luat32@gmail.com,
        location: DallasTX
      }
    },
    restaurants: {
      1: {
        name: Chipotle,
        location: DallasTX,
        menuId: 456,
        userId: 123
      }
    },
    Review: {
      1: {
        title: 'Amazing'
        body: 'Very nice'
        userId: 1
      }
    },
    Bookings: {
      1: {
        userId: 1,
        restaurant_id: 1,
        bookTime: "6:00AM"
      }
    }
  },

  ui: {
    loading: boolean
  },
  
  errors: {
    login: ["Incorrect username or password credentials"]
  },

  session: {
    id: 
    sessionToken:
  }
}
```