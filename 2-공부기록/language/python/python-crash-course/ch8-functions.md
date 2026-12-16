- functions. which are named blocks of code designed to do one specific job. 

## Defining a Function

### Keyword Arguments
- a name-value pair that you pass to a function
```python
def describe_pet(animal_type, pet_name):  
    """Display information about a pet."""  
    print(f"\nI have a {animal_type}.")  
    print(f"My {animal_type}'s name is {pet_name.title()}")  
  
describe_pet(animal_type='hamster', pet_name='harry')
```

### Default Values
- Python Uses the argument value.
	- if not, it uses the parameter's default value
```python
def describe_pet(pet_name, animal_type='dog'):  
    """Display information about a pet."""  
    print(f"\nI have a {animal_type}.")  
    print(f"My {animal_type}'s name is {pet_name.title()}")  
  
describe_pet(pet_name='willie')
```
- When you use default values, any parameter with a default value needs to be listed after all the parameters that don't have default values. 

## Return Values
- The Value the function returns is called a **return value**. 

### Returning a Simple Value
```python
def get_formatted_name(first_name, last_name):  
    """Return a full name, neatly formatted."""  
    full_name = f"{first_name} {last_name}"  
    return full_name  
  
musician = get_formatted_name("jimi", "hendrix")  
print(musician)
```

### Making an Argument Optional
```python
  
def get_formatted_name(first_name, last_name, middle_name=''):  
    """return a full name, neatly formatted."""  
    if middle_name:  
        full_name = f"{first_name} {middle_name} {last_name}"  
    else:  
        full_name = f"{first_name} {last_name}"  
  
    return full_name.title()  
  
musician = get_formatted_name('jimi', 'hendrix')  
print(musician)  
  
musician = get_formatted_name('john', 'hooker', 'lee')  
print(musician)
```

### Returning a Dictionary
```python
def build_person(first_name, last_name):  
    """Return a dictionary of information about a person."""  
    person = {'first': first_name, 'last' : last_name}  
    return person  
  
musician = build_person('jimi', 'hendrix')  
print(musician)
```

## Passing a List
- 