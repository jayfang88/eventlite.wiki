```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "jfang@gmail.com",
        organizedEvents: [1, 3]
      },
      2: {
        id: 2,
        email: "nathanmendes@gmail.com",
        organizedEvents: [2]
      },
      3: {
        id: 3,
        email: "friendo123@gmail.com",
        organizedEvents: [4]
      }
    },
    events: {
      1: {
        id: 1,
        title: "Haight-Ashbury Community Potluck",
        location: "1685 Haight St, San Francisco, CA 94117",
        starts: 2020-04-04 12:30:00,
        ends: 2020-04-05 12:30:00,
        description: "Come have a good time",
        organizer_id: 1,
        category: "Food & Drink"
      },
      2: {
        id: 2,
        title: "Nathan's Birthday Bananza",
        location: "825 Battery St, San Francisco, CA 94111",
        starts: 2020-03-12 20:30:00,
        ends: 2020-03-12 23:59:00,
        description: "Come celebrate Nathan's bday",
        organizer_id: 2,
        category: Social
      },
      3: {
        id: 3,
        title: "",
        location: "",
        starts: 2020-03-12 20:30:00,
        ends: 2020-03-12 23:59:00,
        description: "",
        organizer_id: 1,
        category:
      },
      4: {
        id: 4,
        title: "",
        location: "",
        starts: 2020-03-12 20:30:00,
        ends: 2020-03-12 23:59:00,
        description: "",
        organizer_id: 3,
        category:
      }
    },
    tickets: {

    },
    bookmarks: {

    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    eventForm: ["Event body cannot be blank"]
  },
  session: { currentUserId: 2 }
}
```