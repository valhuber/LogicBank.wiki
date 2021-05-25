The best way to learn Logic Bank:

>>> **Coming from ApiLogicServer?** you must first [install the LogicBank](https://github.com/valhuber/LogicBank#installation) project to run these examples

1. Review the [Overview](Home) and [Managing Rules](Managing-Rules)
for a conceptual background

1. Next, work through the
[Tutorial](https://github.com/valhuber/LogicBankTutorial#readme)
to familiarize yourself with basic operations

1. Then, review the examples below:


| Sample | Requirement   | Illustrates Patterns  |
| :-------------: |:-------------:| :-----:| 
| [Tutorial](https://github.com/valhuber/LogicBankTutorial#readme)     | Sum ```Order.Amount``` to ```Customer.Balance```,<br>check < 2000 | Constrain a derive result (rollup) |
| [Check Credit](Check-Credit)<br> Rules are 40X more concise than [legacy code](by-code)| Compute ```OrderDetail.Amount```,<br>sum ```OrderDetails``` into ```Order``` & ```Customer```,<br>verify Balance <= Limit | Constrain a derived result<br>Chaining<br>Qualified Sum |
| [Sufficient Raise](Sufficient-Raise) | Raises *must* exceed 20% | Use of ```old_row``` |
| [Ship Order](Ship-Order)      | When Orders are shipped,<br>reduce the ```Customer.Balance```, and<br>```Product.UnitsInStock```     |  Illustrates *cascade*, another form of multi-table logic |
| [Orders for Commissioned Employees Only](Orders-for-Commissioned-Employees-Only) | Ensure that the ```Order.EmployeeId``` references an Employee that ```IsCommissioned```     |   Counts as child existence checks |
| [Allocation](Sample-Project---Allocation)  | Allocate ```Payment``` to a set of outstanding ```Orders```,<br>reducing ```CustomerBalance``` |   illustrates *extensibility*, providing a reusable pattern:<br>A *provider* allocates to a set of *recipients*, plus rollups |
| [Banking](Sample-Project---Banking) | Funds Transfer between accounts| A complex transaction using the command pattern | Agile Design |

-------------
> 
> Suggestion: try to imagine the solution, then read the article.