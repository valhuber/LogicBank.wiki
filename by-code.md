This page contrasts

* a conventional approach to building logic by
manual legacy code (200 lines of code, below), vs. 

* the same requirements solved with declarative logic (5 rules, at end)

We begin with the requirements, shown below as a "cocktail napkin spec".

<figure><img src="../raw/main/images/overview/rules-vs-code.png"></figure>

> For a conceptual background, see [Declarative](Declarative)


The specification addresses around a
dozen transactions.  Here we look at:

* **Add Order (Check Credit) -** enter an order/orderdetails,
and rollup to AmountTotal / Balance to check CreditLimit

* **Ship / Unship an Order (Adjust Balance) -** when an Order's DateShippped
is changed, adjust the Customers balance

# Legacy code
These requirements required over 200 lines of legacy code (not counting shareable logic in utils):
* 45 in `examples/nw/logic/legacy/setup.py` to set up listeners ([code here](../blob/main/examples/nw/logic/legacy/setup.py))
* 90 in `examples/nw/logic/legacy/order_code.py` for Order code ([code here](../blob/main/examples/nw/logic/legacy/order_code.py))
* 90 in `examples/nw/logic/legacy/order_detail_code.py` for OrderDetail code ([code here](../blob/main/examples/nw/logic/legacy/order_detail_code.py))
* 27 in `examples/nw/logic/legacy/customer_code.py` for OrderDetail code ([code here](../blob/main/examples/nw/logic/legacy/customer_code.py))

To facilitate comparison, the legacy code is strictly focused on the 5 requirements above:

* The by-hand code **does not** address the cascade of ShippedDate into OrderDetails,
nor its adjustment to Products.

* `test` asserts fail since counts are not implemented in the legacy code

## Example1 - Add Order: Check Credit

Here we focus on placing an
order, and checking credit. The focus here
is on multi-level roll-ups, to compute
the balance and check it against the credit.

Execution begins in [`examples/nw/tests/test_add_order.py`](../blob/main/examples/nw/tests/test_add_order.py).

The import statement `from nw.nw_logic import session` runs
[`examples/nw/logic/__init__`](../blob/main/examples/nw/logic/__init__.py),
which opens the database and registers the listeners.

When `add_order.py` issues commit, sqlalchemy invokes the
[`listeners`](../blob/main/examples/nw/logic/legacy/setup.py).
These forward `before_flush` events to 
[`examples/nw/logic/legacy/order_details_code.py`](../blob/main/examples/nw/logic/legacy/order_detail_code.py)
and [`examples/nw/logic/legacy/order_code.py`](../blob/main/examples/nw/logic/legacy/order_code.py).


#### Adjustment Logic
Adjustments require we access/update rows that were not in the dirty list.
Observations
* for attached parents (like customer, arising
from the `upd_order_shipped` test),
updates are automatic.  They do **_not_**, however, trigger
flush logic.
* for non-attached parents (like customer, arising
from the `add_order` test)
   * you need to read them
   * add them to the session
   * and explicitly invoke their update logic
   (`customer_update(customer, old_customer, a_session)`)
   
   
## Example 2 - Ship / Unship an Order: Adjust Balance

Execution begins in [`examples/nw/tests/test_upd_order_shipped.py`](../blob/main/examples/nw/tests/test_upd_order_shipped.py),
and follows the same paths described above.

Here we explore **old values** - we need
to see what the `ShippedDate` *was*, and
what it is changed *to*:
* If it changed from empty to shipped, we need to decrease the balance.
* If it changed from shipped to empty, we decrease the balance.

Observe the service to get an old_row, so you can code
things like `if a_row.ShippedDate != an_old_row.ShippedDate:`
Flow is as described above, reaching `nw_logic/order_logic.py`
Note the call to `logic_engine/util.get_old_row`.

# By Logic

<figure><img src="../raw/main/images/overview/cocktail-logic-bank.png"></figure>

The logic "cocktail napkin" requirements are implemented with the
following rule-based specification:
```python
Rule.constraint(validate=Customer,
                as_condition=lambda row: row.Balance <= row.CreditLimit,
                error_msg="balance ({row.Balance}) exceeds credit ({row.CreditLimit})")
Rule.sum(derive=Customer.Balance,
         as_sum_of=Order.AmountTotal,
         where=lambda row: row.ShippedDate is None)

Rule.sum(derive=Order.AmountTotal,
         as_sum_of=OrderDetail.Amount)

Rule.formula(derive=OrderDetail.Amount,
             as_expression=lambda row: row.UnitPrice * row.Quantity)
Rule.copy(derive=OrderDetail.UnitPrice,
          from_parent=Product.UnitPrice)
```
