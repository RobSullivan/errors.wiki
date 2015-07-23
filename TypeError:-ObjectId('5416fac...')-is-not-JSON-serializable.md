**What was I doing?**

Writing json to a file

**What was the traceback?**


    In [88]: with open('data.json', 'w') as f:
       ....:     json.dump(data, f)
       ....:
    ---------------------------------------------------------------------------
    TypeError                                 Traceback (most recent call last)
    <ipython-input-88-73999b6da5ca> in <module>()
      1 with open('data.json', 'w') as f:
    ----> 2     json.dump(data, f)
          3

    C:\Python34\lib\json\__init__.py in dump(obj, fp, skipkeys, ensure_ascii, check_circular, allow_nan, cls, indenttors, default, sort_keys, **kw)
    176     # could accelerate with writelines in some versions of Python, at
    177     # a debuggability cost
    --> 178     for chunk in iterable:
    179         fp.write(chunk)
    180

    C:\Python34\lib\json\encoder.py in _iterencode(o, _current_indent_level)
    420             yield from _iterencode_list(o, _current_indent_level)
    421         elif isinstance(o, dict):
    --> 422             yield from _iterencode_dict(o, _current_indent_level)
    423         else:
    424             if markers is not None:

    C:\Python34\lib\json\encoder.py in _iterencode_dict(dct, _current_indent_level)
    394                 else:
    395                     chunks = _iterencode(value, _current_indent_level)
    --> 396                 yield from chunks
    397         if newline_indent is not None:
    398             _current_indent_level -= 1

    C:\Python34\lib\json\encoder.py in _iterencode_list(lst, _current_indent_level)
    315                 else:
    316                     chunks = _iterencode(value, _current_indent_level)
    --> 317                 yield from chunks
    318         if newline_indent is not None:
    319             _current_indent_level -= 1

    C:\Python34\lib\json\encoder.py in _iterencode_dict(dct, _current_indent_level)
    394                 else:
    395                     chunks = _iterencode(value, _current_indent_level)
    --> 396                 yield from chunks
    397         if newline_indent is not None:
    398             _current_indent_level -= 1

    C:\Python34\lib\json\encoder.py in _iterencode(o, _current_indent_level)
    427                     raise ValueError("Circular reference detected")
    428                 markers[markerid] = o
    --> 429             o = _default(o)
    430             yield from _iterencode(o, _current_indent_level)
    431             if markers is not None:

    C:\Python34\lib\json\encoder.py in default(self, o)
    171
    172         """
    --> 173         raise TypeError(repr(o) + " is not JSON serializable")
    174
    175     def encode(self, o):

    TypeError: ObjectId('5416f4ac50330d942206de9a') is not JSON serializable


**Why did it happen?**

Mongo's ObjectId type isn't recognised because it is a BSON object


**How did I get it working?**

Use json_util [http://api.mongodb.org/python/current/api/bson/json_util.html](http://api.mongodb.org/python/current/api/bson/json_util.html) which helps with explicit BSON conversion to and from json 


    from bson import json_util
    ...
    with open('data.json', 'w') as f:
	    json.dump(data, f, indent=4, default=json_util.default)
