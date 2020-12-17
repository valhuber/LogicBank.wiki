## Under Construction!

This page describes features under development,
not implemented in publicly available versions.

## Background
Referential Integrity **(RI)** has been implemented by most modern DBMS products,
addressing:

* **Child Insert / Update** - the parent must exist unless the
Foreign Key has any null values
  
  
* **Parent Update / Delete** of Primary Key - child rows should be affected:

    * **Cascade Update** - propagate the changed key to children
    
    * **Cascade Nullify** - on parent delete, child Foreign Keys are nullified

    * **Cascade Delete** - on parent delete, child rows are deleted
    
### Subsystem Responsibilities

#### SQLAlchemy - Defer RI to Database

SQLAlchemy support governs multiple aspects of RI:

* Database Creation - [```On Delete``` options](https://docs.sqlalchemy.org/en/13/core/constraints.html#on-update-on-delete)

* Internal Session Cache Management - [```Cascade``` options](https://docs.sqlalchemy.org/en/13/orm/cascades.html#unitofwork-cascades)

* Database rows - the philosophy of SQLAlchemy is that DBMS systems are the
proper portion of the architecture to enforce RI,
  so updates to rows are deferred to the DBMS runtime

#### DBMS - Enforce RI

DBMS services can centralize RI, whether or not access is via the ORM.

However, some organizations do not include RI declarations in some
of their databases.  Moreover, the schema is often locked to prevent
impacting applications.  So, applications must find their own
mechanisms to enforce RI.

#### Logic Bank - Enforce RI if not in Database

We therefore provide RI support in Logic Bank, as described below.

## Logic Bank RI Support

### Child Insert / Update

By default, Logic Bank will enforce parent lookups for all updates.
You can defeat it on a per-table basis:

```python
Rule.parent_check(validate=model.ChildClass, error_msg="...", enable=False)
```

### Parent Update / Delete

Declare RI as follows:
```python
Rule.parent_cascade(validate=model.ParentClass, role="child-role-name", action=(delete | update | prevent))
```

