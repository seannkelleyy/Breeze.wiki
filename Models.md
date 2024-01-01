## Entities

<details>
<summary>Income</summary>

    int Id

    string UserId

    string Name

    dateTime Date

    decimal Amount

    budget Budget

</details>
<details>
<summary>Budget</summary>

    int Id

    string UserId

    dateTime Date

    decimal MonthlyIncome

    decimal MonthlyExpenses

    decimal MonthlySavings

</details>
<details>
<summary>User</summary>

    int Id

    string UserId

    int Role

</details>
<details>
<summary>Expense</summary>

    int Id

    string Name

    decimal Amount

    dateTime Date

    category Category

    string UserId

</details>
<details>
<summary>Category</summary>

    int Id

    string Name

    decimal Budget

    decimal CurrentSpend

    dateTime Date

    string UserId

    int BudgetId

</details>

## Domain Model

## Data Model

## Braid Log
This keeps track of issues, blocks, decisions and other major actions on this project.
This must be downloaded, edited, then you must edit this page and add the BRAID log back as a link. Looking for better ways to do this.

[Breeze.BRAID.Log.xlsx](https://github.com/seannkelleyy/Breeze/files/13781640/Breeze.BRAID.Log.xlsx)


