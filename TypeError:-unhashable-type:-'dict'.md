**What was I doing?**

Trying to add a pymongo cursor object as a node of a graph using the next builtin method.

`>>>G.add_node(next(node1))`

**What was the Traceback?**

    Traceback (most recent call last):
      File "<stdin>", line 1, in <module>
      File "C:\Users\r.sullivan\python_sandbox\reference_graph\lib\site-packages\networkx\classes\graph.py", line 373, in add_node
      if n not in self.node:
     TypeError: unhashable type: 'dict'

**Why did it happen?**

Nodes and edges are not specified as NetworkX objects. This leaves you free to use meaningful items as nodes and edges. The most common choices are numbers or strings, but a node can be any hashable object (except None). http://networkx.github.io/documentation/latest/tutorial/tutorial.html 

**Fix**

No fix yet, not settled on how to represent the data.

**More**

‘dict’ is an unhashable type because mutable containers are not hashable. Hashable means an object has a hash value which never changes during its lifetime. It needs a __hash__ method and can be compared to other objects.

Hashability makes an object usable as a dictionary key and a set member.

https://docs.python.org/3/glossary.html#term-hashable 

A mapping object maps hashable values to arbitrary objects. Mappings are mutable objects. One standard mapping type, the dictionary. A dictionary’s keys are almost arbitrary values. Values that are not hashable may not be used as keys.

https://docs.python.org/3/library/stdtypes.html#typesmapping

next() - Retrieve the next item from the iterator by calling it’s __next__() method.

dict object is not an iterator. An iterator is an object representing a stream of data. Repeated calls to the iterator’s __next__() method return successive items in the steram.Iterators are required to have an __iter__() method https://docs.python.org/3.4/glossary.html#term-iterator 
https://docs.python.org/3.4/library/stdtypes.html#typeiter 

can do for i in node1 though.

Do dicts implement iterator protocol?
https://www.python.org/dev/peps/pep-0234/ 

