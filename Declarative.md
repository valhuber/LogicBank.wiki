Under Construction

A very reasonable question is:

    How are rules different from SQL?  They are both declarative...

The question is both reasonable... and important.  Rules are are the
heart of Logic Bank value.  In this document, we'll look into
the key concepts behind rules.

## Logic: Rules + Code (Python)

The term _**Logic**_ Bank was chosen to communicate that logic
is expressed in both:
* Rules: spreadsheet-like expressions for multi-table derivations and constraints
* Code: conventional Python event-handler code -- you
are passed a ```LogicRow```, which includes

   * ```Row``` - an instance of a SQLAlchemy mapped class
   * ```OldRow``` - prior contents

Python code is straightforward.  This page provides important
conceptual background on rules.  Important, because
using rules is key to realizing the value of Logic Bank.

> In fact, a common mistake in using Logic Bank is to
> focus Code (events), because they are familiar.
> Resist this temptation.
> Rules can save an enormous amount of work,
> so it's worth learning about them.


## Are Rules Just "refried SQL"?

Recall the rules for inserting the OrderDetails for an order:
roll up to AmountTotal / Balance and check credit:

<figure><img src="../raw/main/images/overview/cocktail-logic-bank.png" width="800"></figure>

Consider this `Balance` **declarative** rule (line 37):

```python
Rule.sum(derive=Customer.Balance, as_sum_of=Order.AmountTotal,
         where=lambda row: row.ShippedDate is None)  # *not* a sql select sum...
```
<br>

This rule looks much the same as this SQLAlchemy query embedded in your **procedural** Python code:
<br>

```python
qry = session.query(Order.CustomerId, func.sum(Order.AmountTotal))\
    .filter(Order.CustomerId == "ALFKI", Order.ShippedDate == None)
```

<br>

They both seem to be syntactic variations on this sql query:

```sql
select sum("Order".AmountTotal) from "Order"
   where CustomerId = "ALFKI" and ShippedDate is null
```

<br>

Yet, these are _profoundly_ different: the Python code is *procedural*,
the rule is *declarative*.  This table summarizes the **key differences**,
further discussed below:


| Characteristic | Procedural   | Declarative  | Why It Matters |
| :-------------: |:-------------:| :-----:| :-----:|
| Reuse     | Not Automatic | Automatic - all Use Cases | 40X Code Reduction |
| Ordering | Manual | Automatic | Agile Maintenance |
| Invocation | Passive - only if called | Active - call not required | Quality |
| Design      | Fixed     |   Agile | Agile Design |

### Automatic Reuse
SQL / SQLAlchemy statements embedded in a procedural 
language (like Python) return an answer, but maintain
no ongoing "obligation".  If the order amount changes,
your balance variable is not affected.

#### Rules apply to **ALL** rows
Note the rule does not mention a customer - it applies to **all** customers.

#### Rules apply to **ALL** future updates
By contrast, the rule on line 37 commands the
system to "make this so" by the end of every transaction.

No matter how - the system is responsible for how 
and when to do this.

As described in the overview, the logic engine
operates as a listener for SQLAlchemy events.
For each rule, it
* *watches* for changes in referenced values
* *reacts* by obtaining the value and assigning it to
the derived attribute
* *chains*, if the derived attribute is referenced by
still other derivations

In the `balance` example, the `watch` logic
is watching
* the `AmoutTotal`
* the `DateShipped`
* insert, updates and deletes of `Order`
* the foreign key from `Order` to `Customer`

And, of course, these operate in combinations.  Consider
the test [`upd_order_reuse.py`](../blob/master/nw/tests/upd_order_reuse.py),
which illustrates re-use with a number of changes:
* reassign the order to a different customer
* change an OrderDetail (eg, "I'll buy 1 WidgetSet, not 5 Widgets")
   * A different Product
   * A different Quantity

### Automatic Ordering

### Automatic Invocation