```{
  entities: {
    users: {
      1: {
        id: 1,
        email: "ReedHastings@netflix.com",
      },
      2: {
        id: 2,
        email: "RandyFreer@hulu.com",
      },
      3: {
        id: 3,
        email: "kingjames23@gmail.com",
      }
      4: {
        id: 4,
        email: "kevinktom@gmail.com",
      }
    },
    videos: {
      1: {
        id: 1,
        title: "Inception",
        description: "A group of thieves attempt to steal information by entering dreams of dreams of their targets",
        year: "2010",
        genre_ids: [2, 5],
      },
      2: {
        id: 2,
        title: "How I Met Your Mother",
        description: "A NYC man shares a nine season long story to his kids on how he met their mother",
        year: "2005",
        genre_ids: [1],
      },
      3: {
        id: 3,
        title: "Avengers: Endgame",
        description: "Whatever it takes. Avenge the Fallen; Part of the journey is the end.",
        year: "2019",
        genre_ids: [4, 5],
      },
    genres: {
      1: {
        id: 1,
        genre: "Sitcom",
        video_ids: [2],
      },
      2: {
        id: 2,
        genre: "Thriller",
        video_ids: [1],
      },
      3: {
        id: 3,
        genre: "Comedy",
        video_ids: [],
      },
      4: {
        id: 4,
        genre: "Fantasy",
        video_ids: [3],
      },
      5: {
        id: 5,
        genre: "Sci-fi",
        video_ids: [1,3],
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    email: ["Please enter a valid email."],
    password: ["Your password must contain between 4 and 60 characters."],
  },
  session: { currentUserId: 1 }
}```