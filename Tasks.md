### Tasks

Tasks are the most important component of a WoLo Workflow. Each Task describes one Step of your Data pipeline.

A task has 4 mandatory components:

- Input Parameters
- Output Parameters
- The actual action itself
- The success criteria

It also has 2 optional components:

- A set of operations, that will run right before the task
- A set of operations, that will run right after the task

Each Task is represented by a Class and each component is represented by a method of the respective Class. To create a new Task you have to create a new subclass of the wolo.Task class provided by the module. The name of the subclass will be the reference name for your Task. After that you have to add the following methods to your new subclass:
Your new class needs the following methods:

- def input(self) : method must return a list of wolo-parameters. Reformatted inputs are stored in self.inputs and self.i
- def output(self) : method must return a list of wolo-parameters. Reformatted outputs are stored in self.outputs and self.o
- def action(self) : method that contains the action that the task should perform. The optional return parameter is stored in self.report and self.r
- def success(self) : method must return True or a list which evaluate to True for the Task to be considered successful

Furthermore, it can have the following optional methods:

- def before(self) : method contains code that need to be run before everything else in the tasks.
- def after(self) : method contains code that run after everything else in the Task. Can return WoLo Parameters, which will be stored in the log file

A very simple example task showing all methods with an example usecase looks like that:

```python
    import wolo
    class MyTask(wolo.Task):
        def before(self):
            myfile = self.args[0]

        def input(self):
            file = wolo.File("myfile", "filepath")  # wolo.file returns an object with the file path as file.path and its mod date as __str()__
            Self = wolo.Self(self) # gets the sourcecode of the Task itself as input
            return [Self, file]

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


