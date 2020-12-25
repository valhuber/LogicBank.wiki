# Under Construction



## Extensible Automation
Logic Bank **automates transaction logic for databases** -
multi-table constraints and derivations, and actions such
as sending messages or emails.  It is based on Python and
SQLAlchemy, on Object Relational Mapper **(ORM)**,

Such backend logic is a significant element of database systems,
often nearly half.

        Logic Bank can reduce 95% of your backend code by 40X,
            using a combination of Rules and (Python) code.

The premise of Logic Bank is automation, using **spreadsheet-like rules**.
These address over 95% of typical database logic, but that's not
enough.  Virtually all systems include complex logic that
cannot be automated, as well as non-database logic such
as sending emails or messages.

It's therefore imperative to provide **extensibility**,
using standard languages and paradigms.
In this article, we'll briefly review the spreadsheet like rules,
but the main focus is on 2 levels of extensibility:

* **Event Handlers -** "ad hoc" Python functions that you can call

* **Extensible Rules -** learn how to define new rule types, providing

    * **Reuse -** such rules can be used in multiple applications

    * **Discovery -** such rules need to be discoverable by colleagues
    
Find out more, [here](home).

## Spreadsheet-like Rules Automate the "Cocktail Napkin Spec"
We’ve all seen how a clear specification -
just a few lines - balloons into hundreds of lines of code.
This leads to the key design objective for Logic Bank:

    Introduce Spreadsheet-like Rules to
    Automate the "Cocktail Napkin Spec"

The subsections below show how to declare, activate and execute rules.

#### Declare
Below is the implementation of our cocktail napkin spec
to _check credit:_

<figure><img src="../raw/main/images/overview/cocktail-logic-bank.png" width="800"></figure>

In the diagram above, the rules are declared on lines 34-43.
These 5 rules shown in the screen shot
replace several hundred lines of code (40X),
as [shown here](by-code).

#### Activate

Activate the rules while opening your database:
```python
session_maker = sqlalchemy.orm.sessionmaker()
session_maker.configure(bind=engine)
session = session_maker()

LogicBank.activate(session=session, activator=declare_logic)
```
The activate function:
* invokes ```declare_logic``` to load the rules define above
* installs Logic Bank event handlers to listen
to SQLAlchemy ```beforeFlush``` events

#### Execute
Rules are declarative: you do not need to call them, or
order them.  Internally, the Logic Bank event handlers
call the Logic Bank rule engine to perform these services.

## Event Handlers - Ad Hoc Python Functions

While rules are powerful, they cannot automate _everything_.
That leads to the second key design objective:

    Rules must be complemented by code for extensibility,
    and manageability (debugging, source control, etc). 

Python code is straightforward: your event handler is
passed a `LogicRow`, which includes

   * ```Row``` - an instance of a SQLAlchemy mapped class
   * ```OldRow``` - prior contents

Python extensibility is shown on line 45, invoking
the Python event-handler code on line 26.


## Extended Rules

<figure><img src="../raw/main/images/extensibility/rule-extension-audit.png"></figure>