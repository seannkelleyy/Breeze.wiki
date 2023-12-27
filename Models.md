Entities
Entities

- Income
    - int Id
    - string UserId
    - string Name
    - dateTime Date
    - decimal Amount
    - budget Budget
- Budget
    - int Id
    - string UserId
    - dateTime Date
    - decimal MonthlyIncome
    - decimal MonthlySavings
- User
    - int Id
    - string UserId
    - int Role
- Expense
    - int Id
    - string Name
    - decimal Amount
    - dateTime Date
    - category Category
    - string UserId
- Category
    - int Id
    - string Name
    - decimal Budget
    - decimal CurrentSpend
    - dateTime Date
    - string UserId
    - int BudgetId


Domain Model