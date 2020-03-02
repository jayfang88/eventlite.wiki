```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "jfang@gmail.com",
        fname: "Justin",
        lname: "Fang",
        organizedEvents: [1, 3],
        attendingEvents: [1, 2, 3],
        bookmarkedEvents: [2]
      },
      2: {
        id: 2,
        email: "nathanmendes@gmail.com",
        fname: "Nathan",
        lname: "Mendes",
        organizedEvents: [2],
        attendingEvents: [1, 2],
        bookmarkedEvents: []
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
        organizerId: 1,
        category: "Food & Drink",
        ticketType: "Free"
      },
      2: {
        id: 2,
        title: "Nathan's Birthday Bananza",
        location: "825 Battery St, San Francisco, CA 94111",
        starts: 2020-03-12 20:30:00,
        ends: 2020-03-12 23:59:00,
        description: "Come celebrate Nathan's bday",
        organizerId: 2,
        category: "Social",
        ticketType: "Paid"
      },
      3: {
        id: 3,
        title: "Yoga at Golden Gate Park",
        location: "320 Bowling Green Dr, San Francisco, CA 94118",
        starts: 2020-04-19 11:00:00,
        ends: 2020-04-19 12:30:00,
        description: "Join us in some refreshing yoga in beautiful GGP",
        organizerId: 1,
        category: "Health & Fitness",
        ticketType: "Paid"
      }
    },
    tickets: {
      12: {
        id: 12,
        userId: 1,
        eventId: 2
      },
      13: {
        id: 13,
        userId: 2,
        eventId: 1
      },
      14: {
        id: 14,
        userId: 2,
        eventId: 3
      }
    },
    bookmarks: {
      7: {
        id: 7,
        userId: 1,
        eventId: 2
      },
      8: {
        id: 8,
        userId: 2,
        eventId: 3
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    eventForm: ["Event body cannot be blank"]???
  },
  session: { currentUserId: 1 }
}
```