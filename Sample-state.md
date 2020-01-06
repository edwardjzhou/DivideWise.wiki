```javascript
{
  entities: {
    expenses: {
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
        id: 2,
        username: "oliver",
        transactions: [1, 3]
      },
      3: {
        id: 3,
        username: "yin",
        transactions: [2]
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    expenseForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```