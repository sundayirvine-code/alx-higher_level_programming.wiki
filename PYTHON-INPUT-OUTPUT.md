In Python, reading and writing files is relatively simple, thanks to the built-in `open()` function.  
`open()` returns a file object, and is most commonly used with two positional arguments and one keyword argument:  
syntax:  
`open(file_name, mode, encoding=None)`  
- `file_name` is a string that specifies the name of the file to be opened.  
- `mode` is an optional string that specifies the mode in which the file is opened. The mode can be:  
   - 'r': for reading (default)
   - 'r+': opens a file for both reading a nd writing
   - 'w': for writing (overwrites the file or creates it if it does not exist)
   - 'a': for appending to the file (creates the file if it does not exist)
   - 'x': for creating and writing to a new file (raises an error if the file already exists)
   - 'b': for reading/writing binary files.
   - 't': for reading/writing text files (default)

- `encoding` specifie the character encoding of the file. This determine how the file's contents are interpreted as characters. If the file encoding is not specified, the default encoding is usually `UTF-8`. Other encodings include `ASCII`, `UTF-16` and `Windows-1252`.  
```
f = open('workfile', 'w', encoding="utf-8")
```