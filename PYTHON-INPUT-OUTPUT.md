In Python, reading and writing files is relatively simple, thanks to the built-in `open()` function.  
`open()` returns a file object, and is most commonly used with two positional arguments and one keyword argument:  
syntax:  
`open(file_name, mode, encoding=None)`  
- `file_name` is a string that specifies the name of the file to be opened.  
- `mode` is an optional string that specifies the mode in which the file is opened. The mode can be:  
   - 'r': for reading (default)
```
with open('file.txt', 'r') as f:
    data = f.read()
    print(data)
```
   - 'r+': opens a file for both reading a nd writing
```
with open('file.txt', 'r+') as f:
    data = f.read()
    print(data)
    f.seek(0)
    f.write("Modified data")
```
   - 'w': for writing (overwrites the file or creates it if it does not exist)
```
with open('file.txt', 'w') as f:
    f.write("Some data to be written")
```
   - 'a': for appending to the file (creates the file if it does not exist)
```
with open('file.txt', 'a') as f:
    f.write("Additional data")
```
   - 'x': for creating and writing to a new file (raises an error if the file already exists). This is useful when you want to ensure that a file you are creating does not overwrite an existing file.
```
try:
    with open('file.txt', 'x') as f:
        f.write("Some data to be written")
except FileExistsError as e:
    print("File already exists.")
```
   - 'b': for reading/writing binary files.
```
with open('file.txt', 'rb+') as f:
    data = f.read()
    f.seek(0)
    f.write(data)
```
   - 't': for reading/writing text files (default)
```
with open('file.txt', 'rt', encoding='utf-8') as f:
    data = f.read()
    print(data)
```

- `encoding` specifie the character encoding of the file. This determine how the file's contents are interpreted as characters. If the file encoding is not specified, the default encoding is usually `UTF-8`. Other encodings include `ASCII`, `UTF-16` and `Windows-1252`.  
```
f = open('workfile', 'w', encoding="utf-8")
```
When working with text files, it's also possible to run into encoding errors when opening or reading a file if the file's character encoding is not correctly specified. For example, if a file is encoded in `utf-8` and you try to open it using `Windows-1252`, you will run into encoding errors. 
