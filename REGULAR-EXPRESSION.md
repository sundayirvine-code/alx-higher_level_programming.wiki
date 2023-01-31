### INTRO  
Also known as `regex`.  
It is a sequence of characters that define a search pattern.  
It can be used to check if a string contains the specified search pattern.  
While it is a very powerful tool, it is also very dangerous because of its complexity.  
Different languages use different regex engines. This means that a regex in Python for example will be interpreted differently in JavaScript.  

### THE REGEX MODULE  
Python has a built in package called `re`, which can be used to work with regular expressions.  
It provides functions for searching, splitting, and replacing strings based on regular expression patterns.  
Some of the most commonly used functions in the `re` module include:  
- `re.search(pattern, string)`: Searches for the first occurrence of 
   the pattern in the string and returns a match object if a match is 
   found, or `None` if no match is found.   
   ```
   import re
   text = "The price of the item is $10."
   pattern = r"\$\d+"
   match = re.search(pattern, text)
   
   if match:
       print("Match found:", match.group())
   else:
       print("No match found.")

   #Output: Match found: $10
   ```  
   The pattern represents a dolar sign followed by one or more digits. 
   The `group()` method of the match object returns the matching 
   string.    
- `re.findall(pattern, string)`: Returns a list of all non-overlapping 
   occurrences of the pattern in the string as a list of strings. If 
   no matches are found, an empty list is returned.   
   ```
   import re
   text = "The email addresses are john@example.com and 
   jane@example.com."
   pattern = r"[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]\.[a-zA-Z{2,}"
   
   emails = re.findall(pattern, text)
   print("Email addresses:", emails)
  
   #Output Email addresses: ['john@example.com', 'jane@example.com']
   ```  
   The pattern `r"[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}"` is 
   a regular expression pattern for matching email addresses. Here's 
   how it works:
   - `[a-zA-Z0-9._%+-]+`: This part of the pattern matches one or more 
     characters that are either lowercase or uppercase letters, 
     digits, dot, underscore, percent, plus, or hyphen. This pattern 
     represents the `local part` of an email address (e.g. john in 
     john@example.com).
   - `@`: This matches the at symbol `(@)` that separates the local 
     part and the domain part of an email address.
   - `[a-zA-Z0-9.-]+`: This part of the pattern matches one or more 
     characters that are either lowercase or uppercase letters, 
     digits, dot, or hyphen. This pattern represents the `domain part` 
     of an email address (e.g. example.com in john@example.com).
   - `\.`: This matches a dot (.) symbol. The backslash `(\)` is used 
     to escape the special meaning of the dot in regular expressions 
     (which is to match any character)
   - `[a-zA-Z]{2,}`: This part of the pattern matches two or more 
     characters that are either lowercase or uppercase letters. This 
     pattern represents the `top-level domain` of an email address 
     (e.g. com in john@example.com).

     Together, this pattern matches a string that has the form of an 
     email address, with the local part, the at symbol, the domain 
     part, and the top-level domain separated by the appropriate 
     symbols.  

- `re.split(pattern, string)`: Splits the string into a list of 
   strings by separating it at the occurrence of the pattern.  
   ```
   import re

   text = "The price of the product is $100.00"
   pattern = r"\$\d+\.\d+"
   result = re.split(pattern, text)
   print(result)

   #Output: ['The price of the product is ', '']
   ```  
  The pattern `r"\$\d+\.\d+"` is a regular expression pattern that 
  matches strings that represent monetary values
  - The `\$` part of the pattern matches the dollar sign. The 
    backslash is used to escape the special meaning of the dollar sign 
    in regular expressions( which is to match the end of the line)
  - The `\d+` part of the pattern matches one or more digits (0-9). 
    The `\d` sequence is a shorthand character class that matches any 
    digit, and the `+` symbol after it means "one or more."
  - The `\.` part of the pattern matches a decimal point `(.)`. The 
    backslash `(\)` is used to escape the special meaning of the 
    decimal point in regular expressions (which is to match any 
    character).
  - The last `\d+` matches one or more digits after the decimal point.  

- `re.sub(pattern, repl, string)`: Replaces all occurrences of the 
   pattern in the string with the `repl` string and returns the new 
   string.  
   ```
   import re
   text = "The price of an item is $10 but the sale price is $5."
   pattern = r"\$\d+"
   new_text = re.sub(pattern, "USD", text)
   print("New text:", new_text)

   # outputNew text: The price of the item is USD, but the sale price 
   is USD. 
   ```   
   - The `\$` part of the pattern matches the dollar sign. The 
     backslash is used to escape the special meaning of the dollar 
     sign in regular expressions (which is to match the end of a 
     line).
   - The `\d+` part of the pattern matches one or more digits(0-9). 
     The `\d` sequence is a shorthand character class that matches any 
     digit, and the `+` symbol after it means "one or more".   

- `re.compile(pattern)`: Compiles the pattern into a regular 
   expression pattern object.  
   The compiled peattern object can be used for multiple searches in 
   the same string, making it more efficient than compiling the 
   pattern for each search.  

   ```
   import re

   pattern = r"\$\d+\.\d+"
   price_pattern = re.compile(pattern)
   text = "The price of the product is $100.00"
   result = price_pattern.search(text)
   print(result.group())

   #output: $100.00

   ```
   In this example, the `re.compile()` function is used to compile the 
   pattern into a regular expression pattern object named 
   `price_pattern`. The `price_pattern` object is then used to search 
   for a match in the text string using the `search()` method. The 
   `group()` method is used to extract the matched string from the 
   result.
