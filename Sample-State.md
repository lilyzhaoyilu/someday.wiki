 ```JavaScript

const state = {
  entities: {    
    users: {
      11: {
        id: 11,
        username: "demouser",
        imgUrl: "./server default",
        watched: [tt0944947],
        toWatch: [tt4566758],
        interests: ["action", "drama"],
        comments: [1, 3, 5, 7]
      },
    },
    shows: {                       // shows includes both tvSeries and movie
      tt0944947: {
        id: tt0944947,
        title: "Game of Thrones",
        titleType: "tvSeries",
        comments: [2, 8, 11, 12, 16],
        year: {
          seriesStartYear: 2011,
          seriesEndYear: 2019
        },
        genres: ["action", "adventure", "drama", "fantasy", "romance"],
        image: {
          height: 1500,
          id: "/title/tt0944947/images/rm4204167425",
          url: "https://m.media-amazon.com/images/M/MV5BYTRiNDQwYzAtMzVlZS00NTI5LWJjYjUtMzkwNTUzMWMxZTllXkEyXkFqcGdeQXVyNDIzMzcwNjc@._V1_.jpg",
          width: 1102,
        },
      },
      tt4566758: {
        id: tt4566758,
        title: "Mulan",
        titleType: "movie",
        comments: [3, 7, 13, 18, 25],
        year: {
          year: 2020
        },
        genres: ["action", "drama", "fantasy", "family"],
        image: {
          height: 2970,
          id: "/title/tt0120762/images/rm2556312576",
          url: "https://m.media-amazon.com/images/M/MV5BODkxNGQ1NWYtNzg0Ny00Yjg3LThmZTItMjE2YjhmZTQ0ODY5XkEyXkFqcGdeQXVyMTQxNzMzNDI@._V1_.jpg",
          width: 2000
        }
      }
    },
  },
  ui: {
    loading: true / false,
    modal: true / false
  },
  errors: {
    session: ["Invalid credientials"],
    user: [],
    MoviePage: []
  },
  session: { currentUserId: 11 }
}

```