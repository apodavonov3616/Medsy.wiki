{
  entities: {
    pharmaceutical_companies: {
      1: {
        id: 1,
        body: "Horizant",
        company_id: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "dan the man"      
      },
    },
    medication: {
        1: {
           id: 1, 
           name: 2,
           company_id: 2,
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}