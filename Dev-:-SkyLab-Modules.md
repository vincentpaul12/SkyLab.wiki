##Design

###Directory
*Each tool has a directory(module) named after it (this must be the same name used in p2c-tools activate)*
*It contains*
+ `__init__.py`
+ `forms.py`
+ `executables.py`
+ `views.py`

###Files
+ `forms.py`

*Contains Formviews for using tool executables*

*convention in class name: `<executable_name>_form`*


+ `executables.py`

*Contains classes extending abstract class `P2CToolsGeneric`*
*convention in class name: '`<executable_name>_executable`*

