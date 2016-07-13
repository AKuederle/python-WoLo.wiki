Workflows are second most important objects in WoLo. In simple terms, they group
together tasks in a specific order. They allow you to create linear and
parallel workflows from the tasks you created and access the log information
of the them. Workflows are represented by a class inherent from the wolo.workflow
class. It is structured very similarly as the task class. A important thing to
understand, is that one Wokflow class can represent multiple actual Workflows
as a Workflow class can take arguments. To uniquely identify every Workflow
Instance the "name" argument can be specified. If multiple Workflows are
instances of the same Workflow class and have the same (or no) name, they will
overwrite each others save file, which is in 99% of the cases not the intended
behaviour. To run a workflow, the run method can used.

A workflow class must only have one methods:

- tasktree(): Returns a (nested) list of tasks

and can have to optional one:

- before(): Runs directly before all the tasks of the workflow are initialized
- after(): Runs right after all Tasks have finished, independent of any
  failures

Therefore, a very simple example of a Workflow looks like this:

```python
    import wolo
    class MyWorkflow(wolo.Workflow):

        def tasktree():
            # This assumes, that MyTask1 and MyTask2 are WoLo tasks you created
            return MyTask1(), MyTask2()


    if __name__ = '__main__':
        # Create an instance of a workflow with a specific name, to uniquely identify the instance
        workflow = MyWorkflow(name='test')
        # execute the workflow
        workflow.run()
```

# A closer look at the various methods

## Tasktree

The tasktree method is the most important method of a workflow. Its return value
defines the structure and the associated Tasks of a workflow. It's content
itself is not important, but its return value must be a simple or a nested list
containing WoLo Task instances. A nested list marks a paralell work flow, while
a simple lsit marks a linear workflow. As the right sturcture of these lists is
quite important, here are a few examples:

These are valid linear workflows:

```python
return MyTask1(), MyTask2()
return [MyTask1(), MyTask2()]
return [[MyTask1(), MyTask2()]]
```

This means, that these tasks will be run one after each other. If one of the
tasks in the chain failes, the whole workflow will be stopped and its state
until the last succesful task will be run.

This is a simple parallel workflows

```python
return [[MyTask1()], [MyTask2()]]
```

As both elements of the main list are nested in one level, they are considered
sub-tasktrees. Whenever all elements of a tasktree are sub-tasktrees (lists on
there own), they will be run in parallel. This means, that WoLo will try to
run both workflows at the same time using multithreaded or multicore execution
based on the given settings. With this basic concept of linear and parallel
tasks, more complex workflows can be created:

```python
return [[[MyTask1()], [MyTask2()]], MyTask3]
```

This will run the first two Tasks in parallel and if both succeed the third Task
will run, creating a Y-shaped tasktree. Note the extra level of nesting compared
to this:

```python
return [[MyTask1()], [MyTask2()], MyTask3]
```

As this example lags the extra level of nesting around the first two tasks, all
Tasks will run **linearly**. To understand why, let us break it down. In the
first step, Wolo will analyse the main list, and checks, if all of its elements
are valid sub-tasktrees. What it sees is, that elements 1 and 2 are lists and
therefore considered valid sub-tasktrees. However, element 3 is a simple Task
instance. Therefore, the whole Task will be run in a linear way. This means WoLo
will go through the list element by element and try to execute it. As the first
element is a sub-tasktree, WoLo will look inside and decides if the list can be
executed in parallel. As there is only one element, which isn't nested, WoLo
will simply run this Tasks and jump to the second element of the main list. as
the second element is similar to the first one, the same will happen , and just
the nested Task will be executed. At last, the third task will be executed. In
the example before, the main list only had two elements. The first one is a
sub-tasktree and the second one a simple task. Again, WoLo will execute the main
list linearly. However, when trying to execute element 1 it will see, that both
sub-elements are again lists and therefore sub-tasktrees. With all elements
beeing sub-tasktrees, WoLo will execute both of these sub-tasktrees in parallel.
When both finished, WoLo will go to the next element of the main tasktree and
will execute MyTask3.

Here are some more examples. Try to draw the tasktrees for them to fully
understand the concept.

```python
return [[MyTask1()], [MyTask2()], [[MyTask3], [MyTask4]]]
```

This will run MyTask1 and MyTask2 in parallel and afterwards run MyTask3 and
MyTask4 in parallel.

```python
return [[MyTask1()], [MyTask2(), [[MyTask3], [MyTask4]]]]
```

Ok, this one is more complex. WoLo will try to run MyTask1 in parallel to with
all the rest. With the rest being a linear workflow, that first executes
MyTask2 and then executes MyTask3 and MyTask4 in parallel.

When creating tasktrees, don't forget, that you are using Python and that Tasks
can take arguments. In combination, you can do things like this:

```python
return [MyTask(i) for i in range(0, 5)]
```

This will run MyTask 5 times with different arguments.
Here is the same example for parallel execution.

```python
return [[MyTask(i)] for i in range(0, 5)]
```

This could have interesting applications. Let's say you want to try one step of
your data analysis with different parameters. You could create such a workflow
to try them all. If you later realize, that you need to expand the parameter
range, and rerun the workflow, WoLo will only execute the Task with the
parameters you have not ran previously (This would only work, if the passed
parameter was set as an input-parameter for the Task).

As described previously, WoLo will consider every list of Tasks a valid
sub-tasktree. However, other workflow instances are valid sub-tasktrees, too.
This allows you to split your workflow into several small workflows, which can
be run in isolation, when you are working on the specific part of your project.
WoLo will remember these execution, and when you execute your big workflow, the
smaller workflows will only rerun if there are changes to their in- or outputs.

## Before

Similar to the before method of the Task class, this is a optional method of the
Workflow class. It is executed, when the Worklow.run() method is called.
Therefore, it runs right before the all the tasks are initialized. If your tasks
need a database connection or something similar to fetch the import data, it is
a good idea to establish it here. Also, you could use the method to do some work
with the arguments passed to the workflow instance. They are accessible using
self.args and self.kwargs.


## After

The after methods runs after all tasks are executed. It can be used to close
e.g. opened database connections, do some garbage collection, or process and
save the log. This method is also optional.


# Logs

Beside the tasktree method, logs are the second most important thing about
workflows. Therefore, they have a own chapter. Read more about it there.
