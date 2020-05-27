{
  entities: {
    users: {
      1: {
        id: 1,
        email: "andrewcarnegie@gmail.com",
        fname: "Andrew",
        lname: "Carnegie",
        funds_available: $99,999,999,
        portfolio_ids: [1,2],
        transactions_ids: [26, 27, 28, 29, 30]
      }
      2: {
        id: 2,
        email: "f.s.fitzgerald@outlook.com",
        fname: "James",
        lname: "Gatz", 
        funds_available: $98,750,000,
        portfolio_ids: [3],
        transactions_ids: [31, 32, 33, 34, 35]
      }
    },
    stocks: {
      AAPL: {
        id: 1,
        ticker: "AAPL",
        company_name: "Apple Inc."
      },
      AMZN: {
        id: 2,
        ticker: "AMZN",
        company_name: "Amazon.com, Inc."
      },
      FB: {
        id: 3,
        ticker: "FB",
        company_name: "Facebook, Inc."
      },
      GOOG: {
        id: 4,
        ticker: "GOOG",
        company_name: "Alphabet Inc"
      },
      MSFT: {
        id: 5,
        ticker: "MSFT",
        company_name: "Microsoft Corporation"
      }
    },
    watchlist: {
      1: {
        id: 1,
        user_id: 1,
        stock_ids: [1, 2, 5]
      }
      2: {
        id: 2,
        user_id: 2,
        stock_ids: [1, 3, 5]
      }
    }
  }
  ui: {
    loading: true/false,
    smart-tabs: { 
      current: 1,
      tabs: {
        1: { Learn: "Learn as you grow" },
        2: { Manage: "Manage your portfolio" },
        3: { Customize: "Keep tabs on your money" }
      }
    }
  }
  errors: {
    login: ["incorrect username/password combination"],
    funds: ["insufficient funds for this transaction"],
    search: ["no matching results for 'TSLA'"]
  }
  session: { currentUserId: 3 }
}