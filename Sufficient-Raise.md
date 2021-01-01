## Requirement - Raise over 20%
Like your company, our company has HR guidelines that raises *must* exceed 20%.

## Logic

You will find the following logic in [`examples/nw/logic/logic.py`](../blob/main/examples/nw/logic/logic.py):

```python
    def raise_over_20_percent(row: Employee, old_row: Employee, logic_row: LogicRow):
        if logic_row.ins_upd_dlt == "upd" and row.Salary != old_row.Salary:
            return row.Salary >= Decimal('1.20') * old_row.Salary
        return True


    Rule.constraint(validate=Employee,
                    calling=raise_over_20_percent,
                    error_msg="{row.LastName} needs a more meaningful raise")
```

#### Illustrates ```old_row```
Like many transactions, our derivations and constraints depend not just on the update row, but it's prior value.
This is provided with ```old_row```.

#### Illustrates ```calling```
Since this logic is multiple ```if``` statements, it's more convenient to create a new function than
to encode the logic into the rule.  Again,

> logic = rules + python

## Test
You can test this as follows by running [`examples/nw/tests/upd_employee_salary.py`](../blob/main/examples/nw/tests/upd_employee_salary.py)
```
cd logicbank/examples/nw/tests
python upd_employee_salary.py
```
#### Illustrates constraint exceptions
This example deliberately tries to save a bad transaction, and then catches the error to verify the constraint was raised.
