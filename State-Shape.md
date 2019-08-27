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
        menu_id: 456,
        user_id: 123
      }
    },
    Review: {
      1: {
        title: 'Amazing'
        body: 'Very nice'
        user_id: 1
      }
    },
    Bookings: {
      1: {
        user_id: 1,
        restaurant_id: 1,
        book_time: "6:00AM"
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
    session_token:
  }
}