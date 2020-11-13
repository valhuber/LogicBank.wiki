# Allocation 
Allocation is a pattern (more example below), where:

> a ```Provider``` allocates to a list of ```Recipients```, creating ```Allocation Rows```


## Data Model
In this example, imagine a ```Customer``` has a set of outstanding
```Orders```, and pays all/several off with a periodic ```Payment```.

<figure><img src="../raw/main/images/allocation/db.png" width="800"></figure>

When the ```Payment``` is inserted, our system must:
1. Allocate the ```Payment``` to ```Orders``` that have ```AmountOwed```, oldest first
1. Keep track of how the ```Payment``` is allocated, by creating 
a ```PaymentAllocation```
1. As the ```Payment``` is allocated,
   1. Update the ```Order.AmountOwed```, and
   1. Adjust the ```Customer.Balance```
   

## Logic
We create the following rules:

<figure><img src="../raw/main/images/allocation/logic.png" width="800"></figure>

The last rule invokes ```allocate_payment```:
```python
def allocate_payment(row: Payment, old_row: Payment, logic_row: LogicRow):
    def each_payment_allocation(allocation_logic_row, provider_logic_row):
        if provider_logic_row.row.AmountUnAllocated is None:
            provider_logic_row.row.AmountUnAllocated = provider_logic_row.row.Amount
        amount = min(Decimal(provider_logic_row.row.AmountUnAllocated),
                     Decimal(allocation_logic_row.row.Order.AmountOwed))
        provider_logic_row.row.AmountUnAllocated = \
            provider_logic_row.row.AmountUnAllocated - amount
        allocation_logic_row.row.AmountAllocated = amount
        any_left = provider_logic_row.row.AmountUnAllocated > 0
        return any_left

    # unpaid_orders = row.Customer.OrderList
    # https://stackoverflow.com/questions/40524749/sqlalchemy-query-filter-on-child-attribute
    # q = s.query(Parent).filter(Parent.child.has(Child.value > 20))
    test_cust = row.Customer
    unpaid_orders = logic_row.session.query(Order)\
        .filter(Order.AmountOwed > 0, Order.CustomerId == test_cust.Id)\
        .order_by(Order.OrderDate).all()
    allocate(from_provider_row=logic_row,
             to_recipients=unpaid_orders,
             creating_allocation=PaymentAllocation,
             while_calling_allocator=each_payment_allocation)

```

## Sample Transactions in `add_payment.py`
Let's explore [`payment_allocation/tests/add_payment.py`](../blob/master/banking/tests/transfer_funds.py);
here's the key segment:

```python
cust_alfki = session.query(models.Customer).filter(models.Customer.Id == "ALFKI").one()

new_payment = models.Payment(Amount=1000)
cust_alfki.PaymentList.append(new_payment)

session.add(new_payment)
session.commit()
```

<figure><img src="../raw/main/images/allocation/logic-diagram.png" width="800"></figure>

The test illustrates allocation logic,
which operates as follows:
1. The triggering event is the insertion of a ```Payment```, hich:
1. That runs the Event rule (line 41) that performs the allocation,
   1. Obtains the list of recipient orders
   1. Invokes allocate, which 
      1. For each recipient (```Order```), it creates a ```PaymentAllocation```
      1. Links it to the ```Order``` and ```Payment```
      1. Invokes ```each_payment_allocation```, which
         1. Computes the ```AmountAllocated```
         1. Returns a boolean result indicating whether the
         ```Payment``` has been exhausted
1. ```PaymentAllocation``` logic fires, which increments
```Order.AmountPaid``` (per sum rule, line 39)
1. That chains to ```Order``` logic, which recomputes ```AmountOwed```
(per formula rule, line 37)
1. That chains to ```Customer``` to adjust the ```Balance```
 (per sum rule, line 35)

Logic operation is visible in the log:
```
Logic Phase:		BEFORE COMMIT          						 - 2020-11-12 10:51:31,094 - logic_logger - DEBUG
Logic Phase:		ROW LOGIC (sqlalchemy before_flush)			 - 2020-11-12 10:51:31,094 - logic_logger - DEBUG
..Customer[ALFKI] {Update - client} Id: ALFKI, CompanyName: Alfreds Futterkiste, Balance: 1016.00, CreditLimit: 2000.00  row@: 0x103c95370 - 2020-11-12 10:51:31,095 - logic_logger - DEBUG
..Payment[None] {Insert - client} Id: None, Amount: 1000, AmountUnAllocated: None, CustomerId: None, CreatedOn: None  row@: 0x1025f5700 - 2020-11-12 10:51:31,096 - logic_logger - DEBUG
/Users/val/dev/LogicBank/venv/lib/python3.8/site-packages/sqlalchemy/sql/sqltypes.py:661: SAWarning: Dialect sqlite+pysqlite does *not* support Decimal objects natively, and SQLAlchemy must convert from floating point - rounding errors and other issues may occur. Please consider storing Decimal numbers as strings or integers on this platform for lossless storage.
  util.warn(
....PaymentAllocation[None] {Update - Allocate Payment} Id: None, AmountAllocated: 100.00, OrderId: None, PaymentId: None  row@: 0x103c95850 - 2020-11-12 10:51:31,106 - logic_logger - DEBUG
......Order[10692] {Update - Adjusting Order} Id: 10692, CustomerId: ALFKI, OrderDate: 2013-10-03, AmountTotal: 878.00, AmountPaid:  [778.00-->] 878.00, AmountOwed: 100.00  row@: 0x103cb2550 - 2020-11-12 10:51:31,106 - logic_logger - DEBUG
......Order[10692] {Formula AmountOwed} Id: 10692, CustomerId: ALFKI, OrderDate: 2013-10-03, AmountTotal: 878.00, AmountPaid:  [778.00-->] 878.00, AmountOwed:  [100.00-->] 0.00  row@: 0x103cb2550 - 2020-11-12 10:51:31,107 - logic_logger - DEBUG
........Customer[ALFKI] {Update - Adjusting Customer} Id: ALFKI, CompanyName: Alfreds Futterkiste, Balance:  [1016.00-->] 916.00, CreditLimit: 2000.00  row@: 0x103c95370 - 2020-11-12 10:51:31,108 - logic_logger - DEBUG
....PaymentAllocation[None] {Update - Allocate Payment} Id: None, AmountAllocated: 330.00, OrderId: None, PaymentId: None  row@: 0x103c95250 - 2020-11-12 10:51:31,113 - logic_logger - DEBUG
......Order[10702] {Update - Adjusting Order} Id: 10702, CustomerId: ALFKI, OrderDate: 2013-10-13, AmountTotal: 330.00, AmountPaid:  [0.00-->] 330.00, AmountOwed: 330.00  row@: 0x103cb26d0 - 2020-11-12 10:51:31,114 - logic_logger - DEBUG
......Order[10702] {Formula AmountOwed} Id: 10702, CustomerId: ALFKI, OrderDate: 2013-10-13, AmountTotal: 330.00, AmountPaid:  [0.00-->] 330.00, AmountOwed:  [330.00-->] 0.00  row@: 0x103cb26d0 - 2020-11-12 10:51:31,114 - logic_logger - DEBUG
........Customer[ALFKI] {Update - Adjusting Customer} Id: ALFKI, CompanyName: Alfreds Futterkiste, Balance:  [916.00-->] 586.00, CreditLimit: 2000.00  row@: 0x103c95370 - 2020-11-12 10:51:31,114 - logic_logger - DEBUG
....PaymentAllocation[None] {Update - Allocate Payment} Id: None, AmountAllocated: 570.00, OrderId: None, PaymentId: None  row@: 0x103c95c10 - 2020-11-12 10:51:31,116 - logic_logger - DEBUG
......Order[10835] {Update - Adjusting Order} Id: 10835, CustomerId: ALFKI, OrderDate: 2014-01-15, AmountTotal: 851.00, AmountPaid:  [0.00-->] 570.00, AmountOwed: 851.00  row@: 0x103cb2730 - 2020-11-12 10:51:31,118 - logic_logger - DEBUG
......Order[10835] {Formula AmountOwed} Id: 10835, CustomerId: ALFKI, OrderDate: 2014-01-15, AmountTotal: 851.00, AmountPaid:  [0.00-->] 570.00, AmountOwed:  [851.00-->] 281.00  row@: 0x103cb2730 - 2020-11-12 10:51:31,119 - logic_logger - DEBUG
........Customer[ALFKI] {Update - Adjusting Customer} Id: ALFKI, CompanyName: Alfreds Futterkiste, Balance:  [586.00-->] 16.00, CreditLimit: 2000.00  row@: 0x103c95370 - 2020-11-12 10:51:31,121 - logic_logger - DEBUG
Done
Logic Phase:		COMMIT   									 - 2020-11-12 10:51:31,123 - logic_logger - DEBUG
Logic Phase:		FLUSH   (sqlalchemy flush processing       	 - 2020-11-12 10:51:31,124 - logic_logger - DEBUG

add_payment, update completed

```


## The Allocation Pattern

A Provider allocates to a list of Recipients,
creating Allocation Objects

### Examples:

#### Benefits, over Time Period

#### Budget to Departments, to G/L

#### Resources, to Emergency Events

#### Bonus, to Employees

## Key Points

### Extensibility

### Rule Chaining
