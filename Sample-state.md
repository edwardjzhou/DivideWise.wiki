```javascript
{
  entities: {
    bills: {
      1: {
        id: 1,
        lenderId: 1,`
        borrowerId: 2,
        amount: 1000,
        settled: false,
        relatedPayments: []
      },
      2: {
        id: 2,
        lender_user_id: 1,`
        borrower_user_id: 3,
        amount: 1999,
        settled: false,
        relatedPayments: [1,2,3]
      },
      3: {
        id: 3,
        lender_user_id: 2,`
        borrower_user_id: 1,
        amount: 10000,
        settled: false,
        relatedPayments: []
      }
    },
    users: {
      1: {
        id: 1,
        username: "edward",
        relatedBills: [1, 2, 3]      
      },
      2: {
        id: 2,
        username: "oliver",
        relatedBills: [1, 3]
      },
      3: {
        id: 3,
        username: "yin",
        relatedBills: [2]
      }
    },
    payments: {
      1: {
        id: 1,
        amount: 50,
        time: 1578353336
      },
      2: {
        id: 2,
        amount: 1,
        time: 1578353337
      },
      3: {
        id: 3,
        amount: 3,
        time: 1578353338
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    expenseForm: ["Expense form cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```