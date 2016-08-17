Parameters are WoLo's way to register inputs and outputs of your tasks. All your
Parameters will be instances of the WoLo Parameter class or one of its
subclasses. Each subclass can handle a specific type of parameter:

- Parameter: strings, integers, floats, lists, dictionaries \*
- File: Files in form of their path
- Source: Source code of Python objects
- Self: Source of parent class

\* Can be easily expanded. Read more below.

Creating a new Parameter is as easy as creating a new instance of a class:

```python
import wolo

mypara = wolo.Parameter(3, name='mypara')
mypara2 = wolo.Parameter("test", name='mypara2')
myfile = wolo.File("./myinputfile", name='myfile')
myfunc = wolo.Source(myawesomefunction, name='myfunc')

#This will create an paramter with the source code of your Task class itself.
Self = wolo.Self(self)
```

Depending on the type of parameter, different information about the passed object will be stored:

- Parameter: Stores the passed value directly
- File: Stores the path and the timestamp of the last change
- Source: Stores the name of the object and a hash representing the Source
- Self: Source of parent class

Each class has slightly varing arguments, that can be passed:

- Parameter
    - name (string): The name of your Parameter
    - value: The actual value (not the one stored on disk)
    - \_log\_value: The value stored on disk (can be different from value. Read more in the next section)
- File
    - name (string): The name of your Parameter
    - path (string): Path to the file (relative pathes are supported)
    - autocreate (bool, optional): If True, an empty file will be created, if the file does not exist\* (default is False).
- Source
    - name (string): The name of your Parameter
    - object: The object you want to get the source from
- Self
    - Self: class instance of which class you want the source from
    - name (string, optional): The name of your Parameter (default is "Self")

\* This option is recommended to be used with output-files, as it solves issues
with timestamps of non-existing files.

Each parameter object has some attributes, that can be accessed:

- name: The name you passed
- value: The actual value you passed
- \_log\_value: The value that will be stored on disk

Some subclasses also implement additional attributes:

- File
    - path: A Path (see Python Path library) object representing the file
    - parent: The parent folder of the file
    - \_mod\_date: The last modification date of the file
- Source
    - object: The actual object passed (same as value for this class)
    - \_hash: A hash value representing the sourcecode
- Self
    - *See Source*

Furthermore, some subclasses have the 'changed()' method implemented for
convenience. This method will try to get a new \_log\_value (e.g. a timestamp
of an file) and will check, if it differs from the existing one. It will return
True or False depending of the result. However, it will **not** update the
attribute. The \_log\_value will however be updated at the end of a task, so
that always the most current state of the parameter is saved to disk.

# Create your own custom Parameters

To understand Parameters, we have to go a little bit into detail, of how WoLo
works: Every Task has inputs and outputs, which will be checked for changes,
before a Task runs. To do that, WoLo will store the value of each parameter, or
a representation of it, on disk. As the easy to read json format is used, this
value has to be a string, lists, or an integer. This works fine for simple
Parameters, but e.g. Files, functions, class objects, are neither strings nor
lists, WoLo can't use the actual value of the parameter. Therefore, a
representation depending on the type of value is used. This makes the difference
between the actual value of a Parameter and its logvalue.
This can to store objects as Parameters, which are not storable by default.
Just pass a storable logvalue to the Parameter instance like so:

```python
mypara = wolo.Parameter(mycracyobject, name='mypara', _log_value='string_that represents_my_object')
```

If you use a certain type of custom Parameter often, it might be worth it to
create a custom Parameter class. Therefore, create a new class inheriting from
the  wolo.Parameter class. Then you can overwrite the ```__init__``` method to
calculate  the your custom string representation and pass it to the init-method
of the superclass. You can also overwrite the ```_update```-method, when your
parameter is likely to change in-between initialization and the end of the task.
Additionally, you can add further useful functions, you might want to use with
your parameter. As an example, here is the implementation of the File Parameter:

```python
class File(Parameter):
    """Special Parameter Class for files. It uses the timestamp to check for updates.
    name: name for the file/parameter
    path: path to the file
    autocreate: if True it is checked, if the file exists. If not, it will be created. Interesting for output files.

    Notes: The .changed() Method can be used to check if a the timestamp of a file is changed. This can be interesting in the success method.
    """
    def __init__(self, name, path, autocreate=False):
        self.path = Path(path)
        self.parent = self.path.parent
        self.name = name
        if autocreate is True and not self.path.is_file():
            self._create()
        self._mod_date = self._get_mod_date()
        super().__init__(name=self.name, value=str(self.path), _log_value=[str(self.path), self._mod_date])

    def _get_mod_date(self):
        if self.path.is_file():
            mod_date = self.path.stat().st_mtime
        else:
            mod_date = None
        return mod_date

    def changed(self):
        """Check if the timestamp is updated in between runs"""
        return not self._mod_date == self._get_mod_date()

    def _create(self):
        self.parent.mkdir(parents=True, exist_ok=True)
        self.path.open('a').close()

    def _update(self):
        self._mod_date = self._get_mod_date()
        super().__init__(name=self.name, value=self.path, _log_value=[str(self.path), self._mod_date])
```
