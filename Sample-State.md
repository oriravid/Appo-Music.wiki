# Home Page - Sample State

```javascript
{
  entities: {
    artists: {
      1: {
        id: 1,
        name: "Smashmouth",
        bio: "A novelty rock band in the same vein as Presidents of the United States of America, but with surf and garage influences instead of the Presidents' punk\/thrash background, Smash Mouth found a hit in 1997 with the '50s-influenced \"Walkin' on the Sun.\"",
      },
      2: {
        id: 2,
        name: "Rick Astley",
        bio: "With his rich baritone voice and memorable hooks, singer Rick Astley was a pop sensation in the late 1980s and, thanks to the internet prank known as “rickrolling,” a cultural phenomenon in the 2000s.",
      },
    },
    albums: {
      1: {
        id: 1,
        artist_id: 1,
        title: "Astro Lounge",
        genre: "Alternative",
        release_date: "06/08/1999",
        description: "Astro Lounge is the second studio album by the American rock band Smash Mouth, released on June 8, 1999 by Interscope Records. It includes the single \"All Star\", arguably the group's most well-known song, which reached number 4 on the US Billboard Hot 100. Three other singles were released from the album, including \"Waste\" and \"Then the Morning Comes\".",
      },
      2: {
        id: 2,
        artist_id: 2,
        title: "Whenever You Need Somebody",
        genre: "Pop",
        release_date: "12/08/1987",
        description: "Whenever You Need Somebody is the debut studio album by English singer Rick Astley. It was released on 16 November 1987 on RCA Records.",
        },
      },
    songs: {
      1: {
        id: 1,
        album_id: 1,
        title: "Who's There",
        track_number: 1,
        play_count: 129,
      },
      2: {
        id: 2,
        album_id: 1,
        title: "Diggin' Your Scene",
        track_number: 2,
        play_count: 43,
        },
      3: {
        id: 3,
        album_id: 2,
        title: "Never Gonna Give You Up",
        track_number: 1,
        play_count: 412231321,
      },
      4: {
        id: 4,
        album_id: 2,
        title: "Whenever You Need Somebody",
        track_number: 2,
        play_count: 26,
        },
      },
    playlists: {
      1: {
        id: 1,
        user_id: 1,
        title: "Ori's Pool Party Bash Good Vibes Only Sometimes",
      },
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
  },
  session: { 
    currentUser: { id: 1, username: "demo" }
  },
}
```