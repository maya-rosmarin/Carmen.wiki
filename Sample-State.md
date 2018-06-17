```{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'guest_user'
      }
    },
    destinations: {
      cities: {
        1: {
        id: 1,
        name: 'New York',
        latitude: 40.73158,
        longitude:  -74.00691,
        }
      }
    },
    flights: {
      1: {
        id: 1,
        flightId: 'MAYADOG',
        origin: 'Paris ORLY',
        destination: 'New York JFK',
        startTime: 0900,
        endTime: 1500,
        price: 880
      }
    },
    restaurants: {
      1: {
        id: 1,
        name: 'Barrow\'s Pub',
        address: '463 Hudson St',
        reservationTime: 0800,
        price: '$$'
      }
    },
    activities: {
      1: {
        id: 1,
        name: 'Trapeze School New York',
        price: 65,
        reservationTime: 1800
      }
    }
  }
  errors: {
    login: ["Incorrect username/password combination"]
  }
  session: { currentUserId: 1 }
}```