**What was I doing?**
`python source_ref.py`

**What was the Traceback?**
    
    (reference_graph) C:\Users\r.sullivan\python_sandbox\reference_graph\reference_graph>python source_ref.py
    Traceback (most recent call last):
      File "source_ref.py", line 95, in <module>
    seed_reference_list = [i['references'] for i in seed_article][0]
     File "source_ref.py", line 95, in <listcomp>
    seed_reference_list = [i['references'] for i in seed_article][0]
    File "C:\Users\r.sullivan\python_sandbox\reference_graph\lib\site-packages\pymongo\cursor.py", line 977, in next
    if len(self.__data) or self._refresh():
    File "C:\Users\r.sullivan\python_sandbox\reference_graph\lib\site-packages\pymongo\cursor.py", line 902, in _refresh
    self.__read_preference))
    File "C:\Users\r.sullivan\python_sandbox\reference_graph\lib\site-packages\pymongo\cursor.py", line 813, in __send_message
    **kwargs)
    File "C:\Users\r.sullivan\python_sandbox\reference_graph\lib\site-packages\pymongo\mongo_client.py", line 728, in _send_message_with_response
    server = topology.select_server(selector)
    File "C:\Users\r.sullivan\python_sandbox\reference_graph\lib\site-packages\pymongo\topology.py", line 121, in select_server
    address))
    File "C:\Users\r.sullivan\python_sandbox\reference_graph\lib\site-packages\pymongo\topology.py", line 97, in select_servers
    self._error_message(selector))
    pymongo.errors.ServerSelectionTimeoutError: localhost:27017: [WinError 10061] No connection could be made because the target machine actively refused it

**Why did it happen?** 

Didn't start the mongod server.

**Fix**

run `mongod` in separate cmd

**More**

cursor.py has a `_refresh()` method which ‘Refreshes the cursor with more data from Mongo’

When advancing the cursor with a defined `next()` method if the cursor is empty a *StopIteration* is raised. Else a private attribute `_db` is assigned the value of the `collection.database`.

if len(self._data) is true or self.__refresh() is true and then if self.__manipuate is true then it returns an item from the cursor

Cursor can raise ConnectionFailure in _send_message() method

topology.py - An internal class to monitor a topology of one or more servers.


