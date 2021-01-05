# Orientation
This exercise explores the smallest possible example of multi-table
logic, to illustrate the use of Logic Bank.  It's interactive -
you'll implement some rules, with virtually no Python background required.

## Background - Logic Bank

Use Logic Bank to govern SQLAlchemy update transaction logic -
multi-table derivations, constraints,
and actions such as sending mail or messages.
Logic consists of _both:_

* **Rules - 40X** more concise
using a spreadsheet-like paradigm, and

* **Python - control and extensibility,**
using standard tools and techniques

Logic Bank is based on SQLAlchemy - it handles `before_flush` events
to enforce your logic.

## Sample Problem
We will address a 2 table application - Customers and Orders:

* Add an Order to a Customer
* Declare rules to
   * Adjust the Customer Balance, and
   * Verify the Balance <= 2000
  

## Verify Readiness

1. Install as described in the Readme

2. Verify that the following runs, but fails:
```bash
cd examples/tutorial/tests
python run_custom_constraints.py
```

It failed our assert that the balance increased.
This is __expected,__ because there are no rules
to derive the balance.

## Exercise Objectives
Let's fix that.  In the following sections, we'll see how to:
1. Declare Rules
2. Activate Rules
3. Execute Rules

# 1. Declaring Rules

To declare rules, add the following to ```examples/tutorial/logic/rules_bank.py```:

```python
    Rule.constraint(validate=Customer,
                    error_msg="balance ({row.Balance}) exceeds 2000)",
                    as_condition=lambda row: row.Balance <= 2000)

    Rule.sum(derive=Customer.Balance, as_sum_of=Order.AmountTotal)
```
You can paste these rules (see lines 14-18, below - right pane),
or build them with an IDE such as PyCharm using code completion:

<figure><img src="../raw/main/images/tutorial/building-rules.png"></figure>  


# 2. Activating Rules

```examples/tutorial/tests/run_tutorial.py``` illustrates the code
that opens the database and registers the rules (see the yellow highlight):

```python
LogicBank.activate(session=session, activator=declare_logic)
```

Note rules are based on your data model.  **Important considerations apply,**
as described in the [Logic Bank Wiki](Managing-Rules).

# 3. Rule Execution - Like a Spreadsheet
You don't invoke the rules directly; the Logic Base
Rule Engine handles SQLAlchemy `before_flush` events to

* **watch** for changes to referenced attributes
* **react** by running the referencing rules
* changes can **chain** to other rules

You can re-run the test, which should now succeed.

> In the screen shot above, note the **log**, which shows all the rules that fire.


## Rule Execution - Sum
Like spreadsheet cell formulas, derivation rules (like ```sum```)
are _end-conditions_ that the system will ensure are met on commit:

```python
Rule.sum(derive=Customer.Balance, as_sum_of=Order.AmountTotal)
```
Our ```sum``` rule **watches** Orders for Inserts, updates and deletes.
In our test, the rule **reacts** to the insert by
adjusting the customer balance.

### Automatic Reuse
Just as a spreadsheet reacts to inserts, updates and deletes to a summed column,
rules automate adding, deleting and updating orders.  Let's see this in action.

Find this line in
```examples/tutorial/tests/run_tutorial.py```,  and change `False` to `True`:

```
show_reuse = False  # set True to observe reuse in console log
```
Now re-run the test; in the console log below, note how
the balance was reduced - the same rule that
caused it to be increased, above:

```
Logic Phase:		BEFORE COMMIT          						 - 2021-01-05 13:25:43,925 - logic_logger - DEBUG
Logic Phase:		ROW LOGIC (sqlalchemy before_flush)			 - 2021-01-05 13:25:43,925 - logic_logger - DEBUG
..Order[11081] {Update - client} Id: 11081, CustomerId: ALFKI, OrderDate: None, AmountTotal:  [500.00-->] 490.00  row@: 0x109479340 - 2021-01-05 13:25:43,925 - logic_logger - DEBUG
....Customer[ALFKI] {Update - Adjusting Customer} Id: ALFKI, CompanyName: Alfreds Futterkiste, Balance:  [1516.00-->] 1506.00, CreditLimit: 2000.00  row@: 0x1095702e0 - 2021-01-05 13:25:43,926 - logic_logger - DEBUG
Logic Phase:		COMMIT   									 - 2021-01-05 13:25:43,926 - logic_logger - DEBUG
Logic Phase:		FLUSH   (sqlalchemy flush processing       	 - 2021-01-05 13:25:43,926 - logic_logger - DEBUG
```

## Rule Execution - Constraint

Constraint rules are boolean expressions that must be true for
transactions to commit.  Find this line in
```examples/tutorial/tests/run_tutorial.py```,  and change the 500 to 1000:

```python
amount_total = 500  # 500 should work; change to 1000 to see constraint fire
```

Re-run the test; it should now fail with a constraint exception.

# Key Concepts

This completes our simple example.  It has illustrated some
key concepts of logic, as described below.

## Time to Market, Agility

In this [more complex example](Check-Credit), observe that

     5 rules represent the same logic as 200 lines of code

This is because rules are [declarative](Declarative), providing

* **Automatic Reuse:** we might have designed the ```sum``` rule to address
_adding_ orders.  But, like a spreadsheet, they are reused to address
deleting orders, updating Order Amounts, etc.
  
  
* **Automatic Ordering:** rule execution is automatically ordered by dependencies,
eliminating the maintenance headache of where to introduce new logic
  so that it is always called, in the proper order
  
  
## Complexity Handling

In this simple example, the ```sum``` rule changes leads (_chains_) to
the execution of the ```constraint``` rule.  You will typically have more rules that
fire on a transaction, where the chaining simplifies complex transaction logic.

You can explore [more complex examples here](Examples).
  
## Extensibility

In this example, our logic was strictly spreadsheet-like rules.  You will
typically need to extend rules with Python code, as illustrated in
[extensibility, here](Rule-Extensibility).

Just as with regular Python, you can set breakpoints, perform logging, etc.

## Scalability

Scalability depends on SQL tuning.  Logic Base addresses this with
techniques such as:

* __Adjustments -__ in the example above, observe the system added 500 to the 
existing Balance with a 1 row _adjustment_ update - __not__ an expensive
```Select sum``` query

* __Pruning -__ parent (Customer) updates are eliminated altogether if
there is no change to the summed field, the qualification, or the foreign key.
  
You can explore [scalability, here](home#scalability-automatic-pruning-and-optimization).
