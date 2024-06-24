## Entities

<details>
<summary>Budget</summary>

    int Id

    string UserId

    decimal MonthlyIncome

    decimal MonthlyExpenses

    int Year

    int Month

</details>
<details>
<summary>Category</summary>

    int Id

    string UserId

    string Name

    int BudgetId

    decimal Allocation

    decimal CurrentSpend

</details>
<details>
<summary>Income</summary>

    int Id

    string UserId

    int BudgetId

    string Name

    decimal Amount

    int Year

    int Month

    int Day

</details>
<details>
<summary>Expense</summary>

    int Id

    string UserId

    int CategoryId

    string Name

    decimal Amount

    int Year

    int Month

    int Day

</details>
<details>
<summary>Goal</summary>

    int Id

    string UserId

    string Description

    bool IsCompleted

</details>

## Domain Model
![Screenshot 2024-06-24 145554](https://github.com/seannkelleyy/Breeze/assets/94130791/62a770ab-3dad-4198-99af-ecde78040054)

## Data Model
![Screenshot 2024-06-24 145603](https://github.com/seannkelleyy/Breeze/assets/94130791/30201e27-7550-4860-9397-b93400f9d4bb)


## Braid Log
This keeps track of issues, blocks, decisions and other major actions on this project.
This must be downloaded, edited, then you must edit this page and add the BRAID log back as a link. Looking for better ways to do this.

[Breeze.BRAID.Log.xlsx](https://github.com/seannkelleyy/Breeze/files/13781640/Breeze.BRAID.Log.xlsx)


