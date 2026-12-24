# Bank data for the EDM practical sessions

Data for the practical sessions of *Evaluation, Deployment and Monitoring of Models* (EDM), a course of the Degree in Data Science of the Universitat Politècnica de València. The book of the course is at <https://ceferra.github.io/edm-book/>.

**The banks and their customers are invented.** A program wrote every row, and none of them describes a real person.

There is one file for each bank, with about 36,000 consumer loans that customers asked for between January 2024 and December 2025. `bank_00.csv` is the bank of the examples that we see together in class. `bank_01.csv` to `bank_16.csv` are the banks of the students, one for each pair.

```python
import pandas as pd

bank = pd.read_csv("https://raw.githubusercontent.com/ceferra/edm-bank-data/main/bank_00.csv")
```

| Column | What it is |
|---|---|
| `id` | number of the loan |
| `month`, `channel` | when the customer asked for the loan, and where: branch, web or broker |
| `age`, `gender`, `born_abroad` | age in years, `F` or `M`, and whether the customer was born abroad |
| `sector`, `contract`, `years_job`, `income` | the main job; `income` is the net salary, in euros per month |
| `other_debts`, `housing`, `balance` | monthly payments of other debts, type of housing, money in the account |
| `late_payments` | late payments in the customer's record |
| `purpose`, `amount`, `term` | what the loan is for, euros, months |
| `bureau_score` | points in the solvency report: the higher, the safer |
| `reminders_sent` | payment reminders sent to the customer |
| `default` | 1 if the loan was not repaid, 0 if it was |

The files `final1_NN.bin` and `final2_NN.bin`, two for each bank, are for the two challenges of the course. They have new applications, also invented, and they are encrypted: the notebook of each challenge opens them with the key that the teacher gives in the defence.
