JSON (JavaScript Object Notation) is a lightweight data-interchange format that is easy for humans to read and write and easy for machines to parse and generate.  
Serialization is the process of converting an object's state to a format that can be stored or transmitted  
Deserialization is the process of creating an object from a stored or transmitted format.  
The `json` module, which is built into Python's standard library, provides functions for working with JSON.  
In Python, JSON can be used in two ways:  

### 1. `json.dumps()` AND `json.loads()` METHODS  
The `json.dumps()` method can be used to convert a Python object into a JSON string. (Serialization)
 
The `json.loads()` method can be used to convert a JSON string into a Python object.(Deserialization)  
In deserialization process, the `json` module will try to parse the input JSON string and convert it into the most appropriate Python data types, but if the JSON string contains elements that don't have an obvious matching Python data type, it will raise an exception.  
  
```
import json

# a Python object (dict):
x = {
  "name": "John",
  "age": 30,
  "city": "New York"
}

# convert into JSON:
y = json.dumps(x)

# the result is a JSON string:
print(y)

#parse back to python 
z = json.loads(y)
print(z)
```  

### 2. `json.load()` AND `json.dump()` METHODS  
These functions are used to rad and write the json files directly.  
```
import json

# a Python object (dict):
x = {
  "name": "John",
  "age": 30,
  "city": "New York"
}

# Serialize the python object to json file 
with open("file.json", "w") as outfile:
    json.dump(x, outfile)
    
# Deserialize json data from file
with open("file.json", "r") as json_file:
    data = json.load(json_file)

```  
N/B: 
JSON is a language-independent data format, and as such it has a limited set of data types that can be represented. JSON supports the following data types:  
- Numbers (integer and floating-point)
- Strings (double-quoted Unicode with backslash escapement)
- Booleans (true and false)
- Arrays (ordered sequences of values enclosed in square brackets)
- Objects (collections of key-value pairs enclosed in curly braces)  

Python also has additional data types that are not supported by JSON, such as tuples, complex numbers, sets, and bytes. So, when you convert a Python object to a JSON string, you will lose information about the non-supported data types.
Also, When you convert a Python object to a JSON string and then back to a Python object, you might lose information about the original object's type. For example, a Python list and tuple would both be represented as a JSON array and would not be differentiated upon deserialization back to python object.  

### 3. EXCEPTIONS  
- `json.decoder.JSONDecodeError`: This exception is raised when there is an error decoding a JSON document. This can happen when the document is not well-formed, such as if it contains mismatched brackets or unescaped special characters. It also happens when the JSON document is not in the expected format, such as when it has the wrong number of keys or values.

- `TypeError`: This exception can be raised when an object of the wrong type is passed to the `json.dumps()` or `json.dump()` method. For example, if you try to serialize a Python tuple, which is not supported by JSON, this exception will be raised. It can also occur when trying to deserialize json objects that cannot be mapped to python object.

- `FileNotFoundError` : This exception can be raised when you are trying to read/write json file and the file is not found.

- `UnicodeDecodeError` : this error can be raised when the json file contains unexpected encoding format, it might happens when file contain non-ascii characters, and trying to read it as ascii.  

It's a good idea to handle these exceptions in your code, so that your program can gracefully handle errors and provide feedback to the user. You can use try-except block to handle these exceptions and take appropriate action. For example:  
```
import json

try:
    with open("file.json", "r") as json_file:
        data = json.load(json_file)
    print(data)
except json.decoder.JSONDecodeError as e:
    print(f"Error decoding JSON: {e}")
except FileNotFoundError as e:
    print(f"Error: {e}")
except Exception as e:
    print(f"An unexpected error occurred: {e}")
```  
