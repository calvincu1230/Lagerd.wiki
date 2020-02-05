``` 
{
    entities: {
      checkins: {
        1: {
          id: 1,
          body: "forgot to check this in yesterday",
          authorId: 1,
          beerId: 2,
          rating: 3.5,
          toasts: [1,2],
          comments: []
        },

        2: {
          id: 2,
          body: "WOW! This is AMAZING!",
          authorId: 2,
          beerId: 1,
          rating: 4.5,
          toasts: [1,2],
          comments: [2]
        },

        3: {
          id: 3,
          body: "Had to try it for myself!",
          authorId: 2,
          beerId: 2,
          rating: 4.0,
          toasts: [1],
          comments: [1,3]
        }
      },

      users: {
        1: {
          id: 1,
          username: "beerczar",
          imageUrl: "23asd02dfsdf.jpg"
        },
        2: {
          id: 3,
          username: "brewdude",
          imageUrl: "my_face.jpg"
        }
      },

      beers: {
        1: {
          id: 1,
          authorId: 1,
          name: "Coffee Stout",
          imageUrl: "that_beer.jpg",
          style: "Stout",
          abv: "4.5%",
          breweryId: 1
        },
        2: {
          id: 2,
          authorId: 1,
          name: "Hop Bomb",
          imageUrl: "this_beer.jpg",
          style: "IPA",
          abv: "6.0%",
          breweryId: 2
        },
        3: {
          id: 3,
          authorId: 2,
          name: "Sour Power",
          imageUrl: "other_beer.jpg",
          style: "Sour",
          abv: "5.2%",
          breweryId: 1
        }
        
      },
      breweries: {
        1: {
          id: 1,
          name: "Other Half",
          imageUrl: "brewery1.jpg",
          location: "Brooklyn, NY"
        },
        2: {
          id: 2,
          name: "Maine Beer Co",
          imageUrl: "brewery2.jpg",
          location: "Portland, Maine"
        }
      },
      comments: {
        1: {
          id: 1,
          body: "I told you!",
          checkinId: 3,
          authorId: 1
        },
        2: {
          id: 2,
          body: "I gotta try it",
          checkinId: 2,
          authorId: 3
        },
        3: {
          id: 3,
          body: "Great call! I loved it!",
          checkinId: 3,
          authorId: 3
        }
      }
    },

    ui: {
      loading: true/false
    },

    errors: {
      login: ["Incorrect username/password combination"],
      newBeerForm: ["Beer Form body can't be blank"]
    },

    session: { currentUserId: 1 }
}
```