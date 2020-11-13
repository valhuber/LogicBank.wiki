# Allocation 
Allocation is a pattern (more example below), where:

> a ```Provider``` allocates to a list of ```Recipients```, creating ```Allocation Rows```


## Data Model
In this example, imagine a ```Customer``` has a set of outstanding
```Orders```, and pays all/several off with a periodic ```Payment```.

<figure><img src="../raw/main/images/allocation/db.png" width="800"></figure>

### Requirements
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
1. The triggering event is the insertion of a ```Payment```, which:
1. Triggers the Event rule (line 28) that performs the allocation,
by calling the event handler```allocate_payment``` (line 9), which:
   1. Obtains the list of recipient orders
   1. Invokes the system-supplied class ```Allocate```, which:
      1. For each recipient (```Order```), creates a ```PaymentAllocation```
      1. Links it to the ```Order``` and ```Payment```
      1. Invokes the Default ```while_calling_allocator```
      (see note below), which
         1. Computes ```PaymentAllocation.AmountAllocated```
         1. Reduces ```Payment.AmountUnAllocated```
         1. Returns a boolean result indicating whether the
         ```Payment.AmountUnAllocated``` has been exhausted
1. ```PaymentAllocation``` logic fires, which increments
```Order.AmountPaid``` (per sum rule, line 26)
1. That chains to ```Order``` logic, which recomputes ```AmountOwed```
(per formula rule, line 24)
1. That chains to ```Customer``` to adjust the ```Balance```
 (per sum rule, line 22)


#### Default ```while_calling_allocator```
This example does not supply an optional argument:
```while_calling_allocator```.
The [`logic_bank/extensions/allocation.py`](../blob/master/logic_bank/extensions/allocation.py)
provides a default, called ```while_calling_allocator_default```.

This default presumes the attribute names shown in the code.
If these do not match your attribute names, copy / alter this
implementation to your own, and specify it on the constructor
(line 15).

#### Log Output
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
