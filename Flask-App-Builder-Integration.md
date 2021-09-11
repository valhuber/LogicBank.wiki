# See ApiLogicServer
Flask AppBuilder is based on SQLAlchemy, so is naturally
integrated with Logic Bank.  There are 2 approaches:

* [ApiLogicServer](https://github.com/valhuber/ApiLogicServer#readme)
creates an executable, customizable project from
your database.  It is the most straight-forward
approach for use Flask AppBuilder.  Please examine
it for a working example.  


* You can also integrate Logic Bank into your existing
Flask AppBuilder application.  The sections below outline
some of the key considerations.

## Update app module

Alter your [`examples/nw/basic_web_app/app/__init__.py`](../blob/main/examples/nw/basic_web_app/app/__init__.py):
```
appbuilder = AppBuilder(app, db.session)

if use_rules:  # insert this....
    LogicBank.activate(session=db.session, activator=declare_logic)
```
<figure><img src="../raw/main/images/fab/activate-rules.png" width="800"><figcaption>Activate Rules</figcaption></figure>

The code above requires several imports.
Depending on your project structure,
you may need to update Python's search
path.  This was, in fact, required here,
with code like:
```python
sys.path.append(required_path_python_rules)
```
<figure><img src="../raw/main/images/fab/fix-search-path.png" width="800"><figcaption>Fix Search Path</figcaption></figure>


Finally, configure logging:
<figure><img src="../raw/main/images/fab/configure-logging.png" width="800"><figcaption>Configure Logging</figcaption></figure>
