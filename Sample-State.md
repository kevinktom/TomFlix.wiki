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
        genre: "Action",
      },
      2: {
        id: 2,
        title: "How I Met Your Mother",
        description: "A NYC man shares a nine season long story to his kids on how he met their mother",
        year: "2005",
        genre: "Sitcom",
      },
    genres: {
      1: {
        id: 1,
        genre: "Sitcom",
      },
      2: {
        id: 2,
        genre: "Action",
      },
      3: {
        id: 3,
        genre: "Comedy",
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    email: ["Please enter a valid email."],
    phone: ["Please enter a valid phone number."],
    password: ["Your password must contain between 4 and 60 characters."],
  },
  session: { currentUserId: 1 }
}```