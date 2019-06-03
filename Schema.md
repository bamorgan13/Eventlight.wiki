```json

users: {
        id: {
            id: integer,
            email: String,
            full_name: string,
            password_digest: string,
            session_token: string,
            liked_events: array,
          }
        }

events: {
          id: {
              id: integer,
              title: string
              description: string
              creator_id: integer,
              organizer_name: string,
              organizer_description: string,
              start_date: date,
              end_date: date,
              location_id: integer,
              online_url: string,
              price: float,
              type_id: integer,
              topic_id: integer,
              capacity: integer,
              image_url: string,
            }
          }

locations: {
            id: {
                id: integer,
                name: string,
                address: string,
                city: string,
                state: string,
              }
            }

event_registrations: {
                      id: {
                          id: integer,
                          user_id: integer,
                          event_id: integer,
                        }
                      }

types: {
        id: {
            id: integer,
            name: string,
          }
        }

topics: {
        id: {
            id: integer,
            name: string,
          }
        }
```