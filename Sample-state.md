```javascript
{
  entities: {
    bills: {
      1: {
        id: 1,
        lenderId: 1,`
        borrowerId: 2,
        amount: 1000,
        settled: false
      },
      2: {
        id: 2,
        lender_user_id: 1,`
        borrower_user_id: 3,
        amount: 1999,
        settled: true
      },
      3: {
        id: 3,
        lender_user_id: 2,`
        borrower_user_id: 1,
        amount: 10000,
        settled: false
      }
    },
    users: {
      1: {
        id: 1,
        username: "edward",
        transactions: [1, 2, 3]      
      },
      2: {
        id: 25,
        username: "oliver",
        transactions: [1, 3]
      },
      3: {
        id: 25,
        username: "yin",
        transactions: [2]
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
```