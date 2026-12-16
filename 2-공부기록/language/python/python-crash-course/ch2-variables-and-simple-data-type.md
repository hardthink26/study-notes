## Variables
```python
message = "Hello Python World!"  
print(message)  
  
message = "Hello Python Crash Course World!"  
print(message)
```
- change the value of a variable in program at any time. 

### Naming and Using Variables
- Variable names can contain only letters, numbers, and underscores
	- They can start with a letter or an underscore, but not with a number. 
- Space are not allowed in variable names, but underscores can be used to separate words in variable names. 
- Avoid using Python keywords and function names as variable names. 
- Variable names should be short but descriptive 
### Avoiding Name Errors When Using Variables
### Variables Are Labels
- think of variables as labels that you can assign to values. 

## String
- A **String** is a series of characters. 
- Anything inside quotes is considered a string in Python
### Changing Case in a String with Methods
```python
name = "ada lovelace"  
print(name.title())
```
- The dot(.) after name in name.title tells python to make the title() method act on the variable name. 
	- Every method is followed by a set of parentheses
### Using Variables in Strings
```python
first_name = "ada"  
last_name = "lovelace"  
full_name = f"{first_name} {last_name}"  
print(full_name)
```
- To insert a variable's value into a string, place the letter **f** immediately before the opening quotation mark 
	- Put braces around the name or names of any variable you want to use inside the string. 
	- These strings are called **f-strings**. 
		- The f is for format, because Python formats the string by replacing the name of any variable in braces with its value. 
### Adding Whitespace to Strings with Tabs or Newlines
- Whitespace refers to any nonprinting characters, such as spaces, tabs, and end-of-line symbols. 

### Stripping Whitespace
- rstrip(), lstrip(), strip() 

### Removing Prefixes
- removeprefix() 

### Avoiding Syntax Errors with Strings
- A syntax Erroe occurs when Python doesn't recognize a section of program as valid Python code. 
## Numbers
### integers

### Floats
- Python calls any number with a decimal point a float. 
### Integers & Floats
- When dividing any two numbers, even if they are integers that result in a whole number, get a float
	- Python defaults to a float in any operation that uses a float
### Underscores in Numbers
```zsh
>>> universe_age = 14_000_000_000
>>> print(universe_age) // -> 14000000000
```
### Multiple Assignment 
- You can assign values to more than one variable using just a single line of code 
	- This can help shorten your programs and make them easier to read 
```zsh
>>> x, y, z = 0, 0, 0
```
- need to separate the variable names with commas, and do the same with the values, and Python will assign each value to its respective variable. 
### Constant
- use all capital letters to indicate a variable 

