

#Directory
*Each tool has a directory (Python package) named after it (this must be the same name used in p2c-tools activate => p2ctool_name)*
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

`P2CToolsGeneric` contains these functions:  




1. `__init__(self, **kwargs)`  
*Initializes values for these variables:*  
    - self.shell (kwarg : 'shell')  
This is the spur ssh connection shell. Value passed from kwarg 'shell'.  
    - self.task (kwarg : 'task')  
This is an instance of the Task model class queried from the database. Value passed from kwarg 'task'.  
    - self.logger (kwarg : 'logger')  
This is the `self.logger` from bootskylab module. *This log implementation needs improvement.*  
    - self.log_prefix (kwargs : 'log_prefix')  
This is a string to add before each log message. e.g. "tool_name @ task_xx"
    -  self.remote_task_dir = `os.path.join(settings.REMOTE_BASE_DIR, self.task.task_dirname)`  
This is the absolute path of the task directory in the remote cluster.  
    - self.working_dir  
*Set to `self.remote_task_dir` by default.*  
This is where task commands/script will be called from.  

1. `clear_or_create_dirs(self, **kwargs)`  
This creates remote directories in the remote cluster or clears them if they are already existing.  
1. `handle_input_files(self, **kwargs)`  (abstract method)  
This transfers task input files from the SkyLab server to the remote cluster where the task execution will be done. 
1. `run_commands(self, **kwargs)`  (abstract method)  
This calls commands via spur SSH shell to run tool programs/scripts as specified by the task.
1. `handle_output_files(self, **kwargs)`  (abstract method)  
This retrieves output files produced after task execution. The developer can implement his own.  
In the current version of SkyLab, output files are either zipped or transferred as is to the server the, associated as instances of SkyLabFile database model.
1. `run_tool(self, **kwargs)`  (abstract method)  
This serves as a main function. The generic flow of functions calls contains:  
`self.clear_or_create_dirs(task_remote_subdirs=task_remote_subdirs)`  
`self.handle_input_files()`  
`self.run_commands()`  
`self.handle_output_files()`   
1. `test_ssh_connection(self)`
Checks if the ssh connection is still alive via `send_ignore` function of Paramiko Transport class.  
1. `sftp_file_transfer_callback(self, bytes_transferred, total_bytes)`  
A callback function for ssh file upload/download printing bytes transferred.  


*Class name convention: `<tool_simple_name_with_first_letter_capitalized>Executable`*  
Example:  
display name: "AutoGrid4"  
simple name: "autogrid4"  
form class name: "Autogrid4Executable"  




