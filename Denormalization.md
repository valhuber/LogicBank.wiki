Data Independence is a little discussed concept, that can save projects and jobs.  Maybe yours.  Here's now.

## Background: Early Guess, Long Dev, Late Discovery

Agile advocates that projects begin implementation, even in the face of unknowns.  Some of these includes data size and transaction volumes.  Optimizing around these can have a big effect on performance.

The problem is that these unknowns often are not discovered until late "go-live" testing.  And that's _after _the long phase of dev iterations.

That's where _data independence_ comes in: choose technologies and approaches that enable us to maximize the changes we can make _without recoding.  _We want our programs to be independent of  database design decisions - data independence.

Let's take 2 examples.  One is familiar, but a great reminder how technology can support data independence.

## Example 1: Add Missing Index

Back in the day, DBMS systems required that you explicitly name indices on each and every query, in each and every program.  Then, we would discover, late in the project, that a certain access was common, and required an index.

It took time to discover this, and add the index.  The problem is that all the existing programs did not know about the index - they were not independent of this critical aspect of database design.  So, we would have review all of them and make the required revisions.

#### Relational: Physical Data Independence

With the advent of relational database, this huge problem was eliminated.  Knowledge of the index structure was extracted out of each application, replaced by the query optimizer.  We can term this _physical _data independence.

## Example 2: Add Performance Denormalization

But index structure is not the only critical design decision we need to make early.  Another is "performance denormalization".  Consider a rollup, like Customer.Balance:

*   Should I _store_ a rollup?

This provides near-instant access, but requires all accessing programs to maintain it, consistently.

*   Or derive it on the fly?

This approach eliminates the consistency issues, but could perform slowly.

The performance implication can be substantial, particularly in the case of _chained_ rollups - one rollup depends on another.  In our example, the Customer Balance depends on another rollup, Order.OrderTotal (a rollup from OrderDetails).

Such chained rollups can literally prevent deployment.  I personally had a situation where the Service Level Agreement was **3 seconds**, and the result was **3 minutes**.

#### No right answer - Need Logical Data Independence

As with most interesting questions, there's no right answer.  We don't know everything, yet development must start.  The only way to address this is with Data Independence.  Only this time it's not an index, it's the data content itself.  We'll call this _logical data independence._

#### Example: Only Sales Reps can have Orders

Let's consider an example, from this data model where some Employees are "commissioned:"

<figure><img src="../raw/main/images/reps-orders/only-reps-have-orders-db.png" width="800"></figure>

We could add logic to "add order", but we also want to prevent employees from being reclassified as non-commissioned if they are assigned orders.  So, our design is:

1.  Define Employee.order_count
2.  Constraint to ensure order_count can be > 0 _only_ for commissioned

Let's imagine a common scenario where we cannot alter the schema, so can't introduce a new column.

#### Retrieval: Object Model _Virtual Attributes_

Many projects use ORMs (Object Relational Managers) to provide an abstraction level for data access.  These can provide a better programmatic interface (better attribute / object names, type checking / code completion, etc), but many also provide virtual attributes - the ability to define attributes that are not stored in the database, but computed by the ORM.

SQLAlchemy is one such example, where such support is termed "hybrid attributes".  In addition to sums, you can elegantly define counts:

<figure><img src="../raw/main/images/reps-orders/employee-order-count.png" width="800"></figure>

The `models.py` file contains the Python classes that map to our tables, here, `Employee `(note: the file can be generated).``Some quick background orientation:

*   lines 110-115 defined stored columns, so you can code `anEmployee.Salary`
*   line 119 defines a self relationship, so you can code `anEmployee.Manager` to get an employees manager, and `anEmployee.Manages` to get a list of employees managed

Line 123 defines our hybrid (virtual) attribute as Python code.  Note you can set breakpoints (the red dot).

It references `order_count_sql`, defined as follows:

<pre>Employee.order_count_sql = column_property(
    select([func.count(Order.Id)]). \
    where(Order.Id == Order.EmployeeId))</pre>

So now, all of our apps can access this property, without any knowledge of whether it is stored, or derived.  Logical data independence! Well... almost...

#### Update: Logic Bank

We are all set for retrieval, but what about update?  Recall we need to enforce our constraint that only Commissioned Employees can have Orders.

SQLAlchemy support includes "setters" as well (see line 129).  We can leverage this in [**Logic Bank**](https://dzone.com/articles/automate-business-logic-with-logic-bank)**,** a package for SQLAlchemy transaction logic.  It's worth checking out, summarized as follows:

Use Logic Bank to govern SQLAlchemy update transaction logic - multi-table derivations, constraints, and actions such as sending mail or messages. Logic consists of both:

*   Rules - 40X more concise using a spreadsheet-like paradigm, and

*   Python - control and extensibility, using standard tools and techniques

With Logic Bank, we declare our logic in Python, like this:

<figure><img src="../raw/main/images/reps-orders/only-reps-have-orders.png" width="800"></figure>

So, this addresses well the Use Cases we imagined:

1.  Place Order - the Logic Bank rule engine will:
    1.  Adjust Employee.order_count, per the rule on line 72
    2.  Verify our constraint on line 68
2.  Update Employee.IsCommissioned
    1.  Verify our constraint on line 68

#### Bonus: Automatic Reuse Catches Missed Use Case

But there's a bonus.  As inevitably happens, there are Use Cases we forgot to consider:

1.  Move Order from Employee-1 to Employee-2 - the Logic Bank Rule Engine will:
    1.  Adjust Employee-1.order_count down by 1
    2.  Adjust Employee-2.order_count up by 1; this change triggers...
    3.  Verify our constraint on line 68

This is a pretty big deal.  By using a declarative approach, our logic is **_automatically_**_ re-used over all transactions that touch the data - even ones we might have overlooked._

## Summary

Automation should not reduce control, but accelerate our design decisions.