# Allocation 
This illustrates complex logic, including multiple sums,
integrated with a Python event.

## Data Model
`Customers` have `Checking` and `Savings` accounts, with `_Trans` details for deposits and withdrawals.

<figure><img src="../raw/main/images/allocation/db.png" width="800"></figure>


## Logic

<figure><img src="../raw/main/images/allocation/logic.png" width="800"></figure>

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
Let's explore [`payment_allocation/tests/add_payment.py`](../blob/master/banking/tests/transfer_funds.py)


```python
cust_alfki = session.query(models.Customer).filter(models.Customer.Id == "ALFKI").one()

new_payment = models.Payment(Amount=1000)
cust_alfki.PaymentList.append(new_payment)

session.add(new_payment)
session.commit()
```

<figure><img src="../raw/main/images/allocation/logic-diagram.png" width="800"></figure>

Which:
1. Adjusts `derive=CHECKING.Deposits, as_sum_of=CHECKINGTRANS.DepositAmt`
2. Adjusts `derive=CHECKING.ItemCount, as_count_of=CHECKINGTRANS`
3. Which recomputes `derive=CHECKING.AvailableBalance, as_expression=lambda  row: row.Deposits - row.Withdrawls`
4. Which adjusts `derive=CUSTOMER.CheckingAcctBal, as_sum_of=CHECKING.AvailableBalance`

Visible in the log:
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

<figure><img src="../raw/main/images/banking/banking-transfer.png" width="800"></figure>


```python
"""
    ********* Transfer 10 from checking to savings (main test) *********
"""
transfer = models.TRANSFERFUND(TransId=2, FromCustNum=1, FromAcct=1, ToCustNum=1, ToAcct=1, TransferAmt=10, TransDate=trans_date)
print("\n\nTransfer 10 from checking to savings (main test) ")
session.add(transfer)
session.commit()
```

The portion of the log from the main test:
```python
Transfer 10 from checking to savings (main test) 

Logic Phase:		BEFORE COMMIT          						 - 2020-10-06 07:57:35,962 - logic_logger - DEBUG
Logic Phase:		ROW LOGIC (sqlalchemy before_flush)			 - 2020-10-06 07:57:35,962 - logic_logger - DEBUG
..TRANSFERFUND[2] {Insert - client} FromAcct: 1, FromCustNum: 1, ToAcct: 1, ToCustNum: 1, TransDate: 2020-10-01 00:00:00, TransId: 2, TransferAmt: 10  row@: 0x10c634280 - 2020-10-06 07:57:35,963 - logic_logger - DEBUG
Logic Phase:		COMMIT   									 - 2020-10-06 07:57:35,975 - logic_logger - DEBUG
..TRANSFERFUND[2] {Commit Event} FromAcct: 1, FromCustNum: 1, ToAcct: 1, ToCustNum: 1, TransDate: 2020-10-01 00:00:00, TransId: 2, TransferAmt: 10  row@: 0x10c634280 - 2020-10-06 07:57:35,976 - logic_logger - DEBUG
..TRANSFERFUND[2] {Transfer from source to target} FromAcct: 1, FromCustNum: 1, ToAcct: 1, ToCustNum: 1, TransDate: 2020-10-01 00:00:00, TransId: 2, TransferAmt: 10  row@: 0x10c634280 - 2020-10-06 07:57:35,977 - logic_logger - DEBUG
....SAVINGSTRANS[2] {Insert - Deposit to savings} AcctNum: 1, CustNum: 1, DepositAmt: 10, Total: None, TransDate: 2020-10-01 00:00:00, TransId: 2, WithdrawlAmt: 0  row@: 0x10c677a00 - 2020-10-06 07:57:35,979 - logic_logger - DEBUG
....SAVINGSTRANS[2] {Formula Total} AcctNum: 1, CustNum: 1, DepositAmt: 10, Total:  [None-->] 10, TransDate: 2020-10-01 00:00:00, TransId: 2, WithdrawlAmt: 0  row@: 0x10c677a00 - 2020-10-06 07:57:35,988 - logic_logger - DEBUG
......SAVING[1 | 1] {Update - Adjusting SAVING} AcctNum: 1, AcctType: S, AvailableBalance: 0.00, CurrentBalance: 0.00, CustNum: 1, Deposits:  [0.00-->] 10.00, ItemCount:  [0-->] 1, Withdrawls: 0.00  row@: 0x10c6888b0 - 2020-10-06 07:57:35,990 - logic_logger - DEBUG
......SAVING[1 | 1] {Formula AvailableBalance} AcctNum: 1, AcctType: S, AvailableBalance:  [0.00-->] 10.00, CurrentBalance: 0.00, CustNum: 1, Deposits:  [0.00-->] 10.00, ItemCount:  [0-->] 1, Withdrawls: 0.00  row@: 0x10c6888b0 - 2020-10-06 07:57:35,990 - logic_logger - DEBUG
........CUSTOMER[1] {Update - Adjusting CUSTOMER} CheckingAcctBal: 100.00, City: Daytona Beach, CustNum: 1, Name: Tyler Bank, Phone: 5556078094, SavingsAcctBal:  [0.00-->] 10.00, State: FL, Street: 1234 N BEACH ST, TotalBalance: 100.00, ZIP: 32174, emailAddress: tyler.bank@acme.com  row@: 0x10c6775b0 - 2020-10-06 07:57:35,993 - logic_logger - DEBUG
........CUSTOMER[1] {Formula TotalBalance} CheckingAcctBal: 100.00, City: Daytona Beach, CustNum: 1, Name: Tyler Bank, Phone: 5556078094, SavingsAcctBal:  [0.00-->] 10.00, State: FL, Street: 1234 N BEACH ST, TotalBalance:  [100.00-->] 110.00, ZIP: 32174, emailAddress: tyler.bank@acme.com  row@: 0x10c6775b0 - 2020-10-06 07:57:35,993 - logic_logger - DEBUG
....CHECKINGTRANS[2] {Insert - Withdraw from CHECKINGTRANS} AcctNum: 1, ChkNo: None, CustNum: 1, DepositAmt: 0, ImageURL: None, Total: None, TransDate: 2020-10-01 00:00:00, TransId: 2, WithdrawlAmt: 10  row@: 0x10c677280 - 2020-10-06 07:57:35,996 - logic_logger - DEBUG
....CHECKINGTRANS[2] {Formula Total} AcctNum: 1, ChkNo: None, CustNum: 1, DepositAmt: 0, ImageURL: None, Total:  [None-->] -10, TransDate: 2020-10-01 00:00:00, TransId: 2, WithdrawlAmt: 10  row@: 0x10c677280 - 2020-10-06 07:57:36,000 - logic_logger - DEBUG
......CHECKING[1 | 1] {Update - Adjusting CHECKING} AcctNum: 1, AcctType: C, AvailableBalance: 100.00, CreditCode: 1, CreditLimit: 1000.00, CurrentBalance: 0.00, CustNum: 1, Deposits: 100.00, ItemCount:  [1-->] 2, Withdrawls:  [0.00-->] 10.00  row@: 0x10c634310 - 2020-10-06 07:57:36,001 - logic_logger - DEBUG
......CHECKING[1 | 1] {Formula AvailableBalance} AcctNum: 1, AcctType: C, AvailableBalance:  [100.00-->] 90.00, CreditCode: 1, CreditLimit: 1000.00, CurrentBalance: 0.00, CustNum: 1, Deposits: 100.00, ItemCount:  [1-->] 2, Withdrawls:  [0.00-->] 10.00  row@: 0x10c634310 - 2020-10-06 07:57:36,002 - logic_logger - DEBUG
........CUSTOMER[1] {Update - Adjusting CUSTOMER} CheckingAcctBal:  [100.00-->] 90.00, City: Daytona Beach, CustNum: 1, Name: Tyler Bank, Phone: 5556078094, SavingsAcctBal: 10.00, State: FL, Street: 1234 N BEACH ST, TotalBalance: 110.00, ZIP: 32174, emailAddress: tyler.bank@acme.com  row@: 0x10c6775b0 - 2020-10-06 07:57:36,003 - logic_logger - DEBUG
........CUSTOMER[1] {Formula TotalBalance} CheckingAcctBal:  [100.00-->] 90.00, City: Daytona Beach, CustNum: 1, Name: Tyler Bank, Phone: 5556078094, SavingsAcctBal: 10.00, State: FL, Street: 1234 N BEACH ST, TotalBalance:  [110.00-->] 100.00, ZIP: 32174, emailAddress: tyler.bank@acme.com  row@: 0x10c6775b0 - 2020-10-06 07:57:36,004 - logic_logger - DEBUG
Logic Phase:		FLUSH   (sqlalchemy flush processing       	 - 2020-10-06 07:57:36,005 - logic_logger - DEBUG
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
