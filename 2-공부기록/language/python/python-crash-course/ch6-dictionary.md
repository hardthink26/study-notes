## A Simple Dictionary
```python
alien_0 = {'color' : 'green', 'points': 5}  
  
print(alien_0['color'])  
print(alien_0['points'])
```

### Removing Key-Value Pairs
```python
alien_0 = {'color': 'green', 'points': 5}  
print(alien_0)  
  
del alien_0['color']  
print(alien_0)
```

### Using get() to Access Values
- Using keys in square brackets to retrieve the value you're interested in from a dictionary might cause one potential problem
	- if the key you ask for doesn't exist, you'll get an error. 
- sol)
	- the `get()`method requires a key as a first argument
```python
alien_0 = {'color': 'green', 'points': 5}  
  
point_value = alien_0.get('apple', 'No point value assigned')  
print(point_value)
```

## Looping Through a Dictionary

### Looping through All key-Value pairs
```python
user_0 = {  
    'username' : 'efermi',  
    'first' : 'enrico',  
    'last' : 'fermi',  
}  
  
for key, value in user_0.items():  
    print(f"\nkey: {key}")  
    print(f"Value: {value}")
```

### Looping Through All the Keys in a Dictionary
```python
favorite_language = {  
    'jen' : 'python',  
    'sarah': 'c',  
    'edward' : 'rust',  
    'phil' : 'python',  
}  
  
for name in favorite_language.keys():  
    print(name.title())
```

### Looping Through a Dictionary's Keys in a Particular Order
```python
favorite_language = {  
    'jen' : 'python',  
    'sarah' : 'c',  
    'edward' : 'rust',  
    'phil' : 'python',  
}  
  
for name in sorted(favorite_language.keys()):  
    print(f"{name.title()}, thank you for taking the poll")
```

### Looping Through All Values in a Dictionary
```python
favorite_language = {  
    'jen' : 'python',  
    'sarah' : 'c',  
    'edward' : 'rust',  
    'phil' : 'python',  
}  
  
print("The following languages have been mentioned:")  
for language in favorite_language.values():  
    print(language.title())
```

## Nesting

### A List of Dictionaries
```python
alien_0 = {'color': 'green', 'points': 5}  
alien_1 = {'color' : 'yellow', 'points' : 10}  
alien_2 = {'color' : 'red', 'points': 15}  
  
aliens = [alien_0, alien_1, alien_2]  
  
for alien in aliens:  
    print(alien)
```

### A List in a Dictionary
```python
pizza = {  
    'crust' : 'thick',  
    'toppings' : ['mushroom', 'extra cheese'],  
}  
  
print(f"You ordered a {pizza['crust']} - crust pizza "      "with the following toppings:")  
  
for topping in pizza['toppings']:  
    print(f"\t{topping}")
```

### A Dictionary in a Dictionary
```python
users = {  
    'aeinstein':{  
        'first' : 'albert',  
        'last' : 'einstein',  
        'location' : 'princeton',  
    },  
    'mcurie' : {  
        'first' : 'marie',  
        'last' : 'curie',  
        'location' : 'paris',  
    }  
}  
  
for username, user_info in users.items():  
    print(f"\nUsername: {username}")  
    full_name = f"{user_info['first']} {user_info['last']}"  
    location = user_info['location']  
  
    print(f"\tFull name: {full_name.title()}")  
    print(f"\tLocation: {location.title()}")
```