As shown in the Rules Summary, the list of rules is small.  You can learn them in under an hour.

Rules are the "words", and, like writing, their power comes from using them _in combination._. This page summarizes the rules, and illustrates combining them to solve several non-trivial examples.

&nbsp;&nbsp;&nbsp;

## Rules Summary
The table shows excerpts only; see the ```nw``` sample for full syntax.

https://github.com/valhuber/LogicBank/wiki/Copy-Children

|     Rule      |                                          Summary                                           |                                                    Example                                                     |                                                                   Notes                                                                   |
|:-------------:|:------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------------------------------------------------------------:|
|  Constraint   |               Boolean function must be True<br>else transaction rolled back                |          ```row.Balance <= row.CreditLimit```<br>```row.Salary >= Decimal('1.20') * old_row.Salary```          |                                                       Multi-field<br>```old_row```                                                        |
|    Formula    |                               Function computes column value                               |                          row.UnitPrice * row.Quantity<br>row.OrderHeader.ShippedDate                           |                                       lambda, or function<br>Parent ```(OrderHeader)``` references                                        |
|      Sum      | Derive parent-attribute as sum of designated child attribute; optional child qualification | ```Rule.sum(derive=Customer.Balance, as_sum_of=Order.AmountTotal,where=lambda row: row.ShippedDate is None)``` |                                 Parent attribute can be hybrid (virtual)<br>scalable: pruning, adjustment                                 |
|     Count     |        Derive parent-attribute as count of child rows; optional child qualification        |   ```Rule.count(derive=Customer.OrderCount, as_count_of=Order, where=lambda row: row.ShippedDate is None)```   |                                                        Useful for existence checks                                                        |
|     Copy      |                                Child value set from Parent                                 |                                 OrderDetail.ProductPrice = copy(Product.Price)                                 | Unlike formula references, parent changes are not propagated<br>e.g, Order totals for Monday are not affected by a Tuesday price increase |
|     Event     |                                      Python Function                                       |                                  on insert, call ```congratulate_sales_rep```                                  |                           See [Extensibility](Extensibility) for a information on early, row and commit events                            |
| Parent Check  |                                  Ensure Parent row exists                                  |                                          Orders must have a Customer                                           |                                            See [Referential Integrity](Referential-Integrity)                                             |
|  Allocation   |                          Allocate a provider amount to recipients                          |                                    allocate a payment to outstanding orders                                    |                                        See [Allocation](Sample-Project__Allocation) for an example                                        |
|   Copy Row    |                             Create child row by copying parent                             |                                 audit Employee Salary changes to EmployeeAudit                                 |                                               See [Rule-Extensibility](Rule-Extensibility)                                                |
| Copy Children |       Create multiple types of child rows by copying designated children (deep copy)       |                 Clone Order - create a new order, populating OrderDetails from existing order                  |                                    See [Rule-Extensibility](Rule-Extensibility)<br>See [Clone Order](Copy-Children)                                    |

&nbsp;&nbsp;&nbsp;

# Learning Rules

The best way to learn Logic Bank:

1. Review the list of rules above

1. Then, review the examples below:


| Sample | Requirement   | Illustrates Patterns  |
| :-------------: |:-------------:| :-----:| 
| [Check Credit](Check-Credit)<br> Rules are 40X more concise than [legacy code](by-code)| Compute ```OrderDetail.Amount```,<br>sum ```OrderDetails``` into ```Order``` & ```Customer```,<br>verify Balance <= Limit | Constrain a derived result<br>Chaining<br>Qualified Sum |
| [Sufficient Raise](Sufficient-Raise) | Raises *must* exceed 20% | Use of ```old_row``` |
| [Ship Order](Ship-Order)      | When Orders are shipped,<br>reduce the ```Customer.Balance```, and<br>```Product.UnitsInStock```     |  Illustrates *cascade*, another form of multi-table logic |
| [Orders for Commissioned Employees Only](Orders-for-Commissioned-Employees-Only) | Ensure that the ```Order.EmployeeId``` references an Employee that ```IsCommissioned```     |   Counts as child existence checks |
| [Allocation](Sample-Project---Allocation)  | Allocate ```Payment``` to a set of outstanding ```Orders```,<br>reducing ```CustomerBalance``` |   illustrates *extensibility*, providing a reusable pattern:<br>A *provider* allocates to a set of *recipients*, plus rollups |
| [Banking](Sample-Project---Banking) | Funds Transfer between accounts| A complex transaction using the command pattern | Agile Design |

-------------
> 
> Suggestion: try to imagine the solution, then read the article.