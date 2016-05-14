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

*Class name convention: `<function>_<executable_name>_form`*

Example: `use_gamess_form`



+ `executables.py`

*Contains classes extending abstract class `P2CToolsGeneric`*

*Class name convention: '`<executable_name>_executable`* (required)

Example: `gamess_executable`

