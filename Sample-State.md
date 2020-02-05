```json
{
    entities: {
      checkins: {
        1: {
          id: 1,
          body: "forgot to check this in yesterday",
          author_id: 1,
          beer_id: 2,
          rating: 3.5,
          toasts: [1,2],
          comments: []
        },

        2: {
          id: 2,
          body: "WOW! This is AMAZING!",
          author_id: 2,
          beer_id: 1,
          rating: 4.5,
          toasts: [1,2],
          comments: [2]
        },

        3: {
          id: 3,
          body: "Had to try it for myself!",
          author_id: 2,
          beer_id: 2,
          rating: 4.0,
          toasts: [1],
          comments: [1,3]
        }
      },

      users: {
        1: {
          id: 1,
          username: "beerczar",
          image_url: "23asd02dfsdf.jpg"
        },
        2: {
          id: 3,
          username: "brewdude",
          image_url: "my_face.jpg"
        }
      },

      beers: {
        1: {
          id: 1,
          name: "Coffee Stout",
          image_url: "that_beer.jpg",
          style: "Stout",
          abv: "4.5%",
          brewery_id: 1
        },
        2: {
          id: 2,
          name: "Hop Bomb",
          image_url: "this_beer.jpg",
          style: "IPA",
          abv: "6.0%",
          brewery_id: 2
        },
        3: {
          id: 3,
          name: "Sour Power",
          image_url: "other_beer.jpg",
          style: "Sour",
          abv: "5.2%",
          brewery_id: 1
        }
        
      },
      breweries: {
        1: {
          id: 1,
          name: "Other Half",
          image_url: "brewery1.jpg",
          location: "Brooklyn, NY"
        },
        2: {
          id: 2,
          name: "Maine Beer Co",
          image_url: "brewery2.jpg",
          location: "Portland, Maine"
        }
      },
      comments: {
        1: {
          id: 1,
          body: "I told you!",
          checkin_id: 3,
          author_id: 1
        },
        2: {
          id: 2,
          body: "I gotta try it",
          checkin_id: 2,
          author_id: 3
        },
        3: {
          id: 3,
          body: "Great call! I loved it!",
          checkin_id: 3,
          author_id: 3
        }
      }
    },

    ui: {
      loading: true/false
    },

    errors: {
      login: ["Incorrect username/password combination"],
      new_beer_form: ["Beer Form body can't be blank"]
    },

    session: { current_user_id: 1 }
}
```