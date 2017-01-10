

#Directory
*Each tool has a directory(module) named after it (this must be the same name used in p2c-tools activate)*
*It contains*
+ `__init__.py`
+ `install.py`
+ `forms.py`
+ `executables.py`
+ `views.py`

#Files
## `install.py`  
*Contains the `insert_to_db` function*  
This function inserts a toolset and all its subtoools to the database, and associates them in a toolset-tool relationship.  
A toolset has a set of tools, a tool has a parent toolset.

## `forms.py`

*Contains form classes for submitting tasks for tools*  

*Class name convention: `<tool_simple_name_with_first_letter_capitalized>Form`*  
  
Example:  
display name: "AutoGrid4"  
simple name: "autogrid4"  
form class name: "Autogrid4Form"  

NOTE: This convention on naming form classes is not required because some tools require more than a single form.  



## `executables.py`  
*Contains classes extending abstract class `P2CToolsGeneric` which contains abstract methods than need to be implemented*  

*Class name convention: `<tool_simple_name_with_first_letter_capitalized>Executable`*  
Example:  
display name: "AutoGrid4"  
simple name: "autogrid4"  
form class name: "Autogrid4Executable"  


