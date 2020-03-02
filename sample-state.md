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
        organizer_id: 1,
        category: "Food & Drink",
        ticket_type: "Free"
      },
      2: {
        id: 2,
        title: "Nathan's Birthday Bananza",
        location: "825 Battery St, San Francisco, CA 94111",
        starts: 2020-03-12 20:30:00,
        ends: 2020-03-12 23:59:00,
        description: "Come celebrate Nathan's bday",
        organizer_id: 2,
        category: "Social",
        ticket_type: "Paid"
      },
      3: {
        id: 3,
        title: "Yoga at Golden Gate Park",
        location: "320 Bowling Green Dr, San Francisco, CA 94118",
        starts: 2020-04-19 11:00:00,
        ends: 2020-04-19 12:30:00,
        description: "Join us in some refreshing yoga in beautiful GGP",
        organizer_id: 1,
        category: "Health & Fitness",
        ticket_type: "Paid"
      }
    },
    tickets: {
      12: {
        id: 12,
        user_id: 1,
        event_id: 2
      },
      13: {
        id: 13,
        user_id: 2,
        event_id: 1
      },
      14: {
        id: 14,
        user_id: 2,
        event_id: 3
      }
    },
    bookmarks: {
      7: {
        id: 7,
        user_id: 1,
        event_id: 2
      },
      8: {
        id: 8,
        user_id: 2,
        event_id: 3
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