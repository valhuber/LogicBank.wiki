## Under Construction!

This page describes features under development,
not implemented in publicly available versions.

## Background
Referential Integrity **(RI)** has been implemented by most modern DBMS products,
addressing:

* **Child Insert / Update** - parent check: the parent must exist unless the
Foreign Key has any null values
  
  
* **Parent Update / Delete** of Primary Key - child rows should be affected:

    * **Cascade Update** - propagate the changed key to children
    
    * **Cascade Nullify** - on parent delete, child Foreign Keys are nullified

    * **Cascade Delete** - on parent delete, child rows are deleted
    
## Subsystem Responsibilities

### DBMS - Enforce RI

DBMS services can centralize RI, whether or not access is via the ORM.

However, some organizations do not include RI declarations in some
of their databases.  Moreover, the schema is often locked to prevent
impacting applications.  So, applications must find their own
mechanisms to enforce RI.

Some databases, such as SqlLite, do not provide RI support.


### SQLAlchemy


#### Parent Check - not provided (rely on DBMS), so use Logic Bank rule
The philosophy of SQLAlchemy is that DBMS systems are the
proper portion of the architecture to enforce RI,
so updates to rows are deferred to the DBMS runtime.

##### Use Logic Bank to enforce Parent Check

```python
Rule.parent_check(validate=model.ChildClass, error_msg="...", enable=True)
```

#### Cascade Delete / Nullify - ORM support provided
As shown below, SQLAlchemy provides
[cascade support](https://docs.sqlalchemy.org/en/14/orm/cascades.html)
for child row behavior based on the ```relationship cascade``` property:
when parent rows are deleted:
* Cascade Delete - e.g., delete each Order Detail when an Order is deleted
* Cascade Nullify - e.g., change the Employees' department to Null when
  a Department is deleted
  
```
    ChildList = relationship("Child"
                             , backref="Parent"
                             , cascade="all"  # cascade delete
                             # , passive_deletes=True  use *only* when DBMS does the cascade delete
                             # for LogicBank delete logic
                             , cascade_backrefs=True
                             )
    ChildOrphanList = relationship("ChildOrphan"
                                   , backref="Parent"
                                   , cascade="save-update, merge, refresh-expire, expunge"
                                   # no delete option means "nullify"
                                   , cascade_backrefs=True
                                   )
```
For further information, see:

* Database Creation - [```On Delete``` options](https://docs.sqlalchemy.org/en/13/core/constraints.html#on-update-on-delete)

* Internal Session Cache Management - [```Cascade``` options](https://docs.sqlalchemy.org/en/13/orm/cascades.html#unitofwork-cascades)


Using these Cascade options triggers ORM support for:
1. Database Creation (DDL)
1. Parent Update Cascade operations: 
  1. both the Cascade Delete / Nullify operations on child rows, _and_
  1. the ```beforeFlush``` delete events for child rows


##### ```passive_delete``` - DBMS doing cascade, disable ORM cascade processing

Use the ```passive_delete``` option to ***suppress*** ORM
Cascade Delete / Nullify when relying on DBMS cascade processing.

Logic Bank is sensitive to this option: for cascade deletes, it will visit each child row
to run its logic.  This is required to adjust _other_ parent rows.  For example,
you might delete an Order, which cascade-deletes the Order Details, but each Order
Details needs to adjust a Product.

In such cases, you will see log entries containing:
```
Cascade Delete to run rules on
```
Note: all the Logic Bank examples use SqlLite.  Since it does not enforce
cascade, there are no examples of ```passive_delete```
