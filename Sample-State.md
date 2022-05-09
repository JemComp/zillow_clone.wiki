```javascript 
{
{
  entities: {
    users: {
      1: {
        id: 1,
        email: james_berth@gmail.com
      },
      2: {
        id: 2,
       email: terribleSeller@yahoo.com
      },
      3: {
        id: 3,
        email: harrysmith@gmail.com
      }
    },
    houses: {
      11: {
        id: 11,
        adress: "1234 Merritt St"
       zip code: 94114
	beds: 2
	baths: 2
	description: "What a nice house"
	price: 2300000
      },
      23: {
        id: 23,
        adress: "8910 Naples St"
       zip code: 94112
	beds: 3
	baths: 3
	description: "Has a great View!"
	price: 1800000
    },
    favorites: {
        8: {
           id: 8, 
           userId: 2,
           chirpId: 11
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    houseForm: ["House information cannot be blank"],
  },
  session: { currentUserId: 20 }
}