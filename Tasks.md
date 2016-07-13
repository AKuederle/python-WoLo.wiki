Tasks are the most important component of a WoLo Workflow. Each Task describes
one Step of your Data pipeline.

A task has 4 mandatory components:

- Input Parameters
- Output Parameters
- The actual action itself
- The success criteria

It also has 2 optional components:

- A set of operations, that will run right before the task
- A set of operations, that will run right after the task

Each Task is represented by a Class and each component is represented by a
method of the respective Class. To create a new Task you have to create a new
subclass of the wolo.Task class provided by the module. The name of the subclass
will be the reference name for your Task. However, as a Task can take arguments,
it is possible to create multiple Tasks from one Task class. To make your Task
class functional you have to add the following methods to your new subclass:

- def input(self) : method must return a list of wolo-parameters. Reformatted
  inputs are stored in self.inputs and self.i
- def output(self) : method must return a list of wolo-parameters. Reformatted
  outputs are stored in self.outputs and self.o
- def action(self) : method that contains the action that the task should
  perform. The optional return parameter is stored in self.report and self.r
- def success(self) : method must return True or a list which evaluate to True
  for the Task to be considered successful

Furthermore, it can have the following optional methods:

- def before(self) : method contains code that need to be run before everything
  else in the tasks.
- def after(self) : method contains code that run after everything else in the
  Task. Can return WoLo Parameters, which will be stored in the log file

A very simple example task showing all methods with an example usecase looks
like that:

```python
    import wolo
    class MyTask(wolo.Task):
        def before(self):
            myfile = self.args[0]

        def input(self):
            myfile = wolo.File("myfile", "filepath")  # wolo.file returns an object with the file path as file.path and its mod date as __str()__
            Self = wolo.Self(self) # gets the sourcecode of the Task itself as input
            return [Self, myfile]

        def action(self):
            # do awesome stuff
            return "Everything is great" # this will be stored in self.report

        def output(self):
            return [wolo.File("outfile", "fielpath")]

        def success(self):
            outputs_changed = self.outputs["outfile"].changed() # checks if output file changed
            return [outputs_changed]

        def after(self):
            print(self.report) # print the action results
            report = wolo.Parameter("report", self.report)
            return report  # This will be stored in self.info and stored in the Log file
```

## A closer Look at the various Methods

### Before

The before-method is called during the initialization of the task. This means it
will run, when you initialize your workflow. As it runs before every other
method in the task it can be used to handle passed arguments as well as for
setting up connections needed to get the input or output values. It should,
however, not be used to set up e.g. server connections needed in the run method,
as their might be a significant time difference between the initialization of
the task (and therefore, the execution of the before method) and the execution
of the run method.

### Input

Inside the input method, all input parameters are defined. The actual content of
the method is not important. However, it has to return a list of WoLo Parameter
objects. It is also called on initialization, so that the input parameters are
available even without actually executing the action of the Task. Input
Parameters can be any kind of dependency. The values of dependencies will be
stored and compared between runs. That allows WoLo to execute the time consuming
part of a Task only if its inputs (or outputs) have changed. Most commonly used
dependencies are files (represented by the wolo.File Parameter), sourcecode of
the another Python object (represented by the wolo.Source Parameter), the
Sourcecode of your Task class itself (represented by the wolo.Self Parameter) or
a arbatory Python variable (represented by the wolo.Parameter object). Using the
last the option, you can pass basically every kind of dependency to a WoLo Task.
How a Parameter is created and how to create custom Parameter Classes will be
further explained in the Parameter article.
**Note**: The return value on the input method can be ```None```. In this case,
the tasked will always run.

### Action

The action method is basically the heart of the task. Every code in this method
will be executed if the Task actually runs. To make the best use of WoLo you
should define all parameters and dependencies for this code in the input and
output method, so that they are tracked by WoLo. You can access the parameters
defined there using the provided named tuples self.inputs (or self.i) and
self.outputs (or self.o). The action class doesn't need to have a return value.
However, it could be practical to return performance information of your code.
This kind of information can be used in the success or after method. The return
value of the action method is stored in the self.report (or self.r) parameter.

### Output

The output method is very similar to the input method as it defines dependencies
for the Task. It has to return a list of Wolo Parameters, too. When thinking
about the output parameters, it is important to keep in mind, that all the
information needed for these parameters must be available without running the
action method. Otherwise, it wouldn't be possible to determine if one of the
dependencies changed in between runs without actually executing the Task. A
typically output parameter would be files that are changed by your action
method. Even though, they are generated or modified by the action method, it is
possible to check if they have changed between to runs without executing the
action method. Other possible parameters would database entries or pickeled
python objects.
**Note**: The return value on the output method can be ```None```. In this case,
the tasked will always run.

### Success

The success method is from fundamental importance for your task. Depended on its
output WoLo will decide if the Task failed or not. If a tasks fails all other
tasks which would have been executed afterwards in a linear workflow won't run
until the problem is solved. Again, the actual content of the method is not
important. However, its return value has to be a list of booleans. If all of
them evaluate to True, the task is considered successful. As the success method
only runs after the action method, you can use information stored in the
self.report variable (like an exit code), to check if the action method ran as
expected. You can make use of the inbuild functions of some of the parameter
objects. For example the File parameter has the changed() method, which will
compare the timestamps of the file from before the execution of the action
method with afterwards. So, you could check if the action method actual modified
your output file as planned.

### After

The after method is an optional method, which is called after the success
method. Its purpose is to provide performance information to the user, after a
task was executed. It could be used to print the actual output of the task or
some meta information. The method can have a return value consisting of a list
of WoLo Parameters. If a return value is provided, it will be stored alongside
the other parameters in the log file, so that it can be accessed without
executing the action method. However, this information will not be used to
decide if a Task should be executed or not. It is purely for informational
purpose. An example use-case: Imagine you have a couple of tasks which calculate
fit functions for your data. The most important parameter to determine how good
such a fit is would be R value of your fit. You could use the self.report
variable to pass this value from the action method to the after method and store
it as WoLo parameter in self.info by returning it in the after method. This way
you could use the WoLo log of you whole workflow to get a quick and structured
overview of all of your fits without even reviewing all the output data
individually. (A similar example with code can be found in the example-folder of
the project)

# In-Built Variables

All class objects inherent from the wolo.task class have some inbuild variables,
a s already mentiened before. Here is just a brief listing of all of them:

- self.args : All arguments passed to the Task class on creation of an instance.
- self.kwargs : All key-value arguments passed to the Task class on creation of an instance.
- self.inputs : A dictionary holding all the input parameter (return values of the input-method) objects as values with the parameter names as keys
- self.i : Just a short version of self.inputs
- self.outputs : A dictionary holding all the output parameter (return values of the output-method) objects as values with the parameter names as keys
- self.o : Just a short version of. self.outputs
- self.report : A variable holding whatever the action method returns
- self.r : Just a short version of self.report

# Exception Handling

All user defined functions (before, after, input, output, action) are executed
inside try-except statements to avoid failure of an entire workflow because of a
coding error. However, a Task will only be marked as failed, if an exception
occurs in the action method. All other exceptions will just be printed out to
the console.
