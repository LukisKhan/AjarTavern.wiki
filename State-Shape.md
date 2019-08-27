```js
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
        restaurantId: 1,
        bookTime: "6:00AM"
      }
    }
  },

  ui: {
    modualOpen: true
  },
  
  errors: {
    userErrors: ["Incorrect username or password credentials"],
    sessionErrors: ["Please login"],
    reviewErrors:["Review requires a title", "Review requires a body"]
  },

  session: {
    id: 
    sessionToken:
  }
}
```