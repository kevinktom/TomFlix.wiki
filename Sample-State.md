{
  entities: {
    users: {
      1: {
        id: 1,
        email: "ReedHastings@netflix.com",
        authorId: 11,
      },
      2: {
        id: 2,
        email: "RandyFreer@hulu.com",
        authorId: 25,
      },
      3: {
        id: 3,
        email: "kingjames23@gmail.com",
        authorId: 11,
      }
    },
    videos: {
      1: {
        id: 1,
        title: "Inception",
        description: "A group of thieves attempt to steal information by entering dreams of dreams of their targets",
        description: "",
description: "",
description: "",
description: "",
      },
      2: {
        id: 2,
        title: "How I Met Your Mother",
        authoredChirpIds: [2],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    chirpLikes: {
      10: {
        likerId: 11,
        chirpId: 1,
      },
      11: {
        likerId: 25,
        chirpId: 1,
      },
      12: {
        likerId: 25,
        chirpId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}