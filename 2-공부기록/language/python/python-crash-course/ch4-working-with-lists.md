### Looping Through an Entire List
```python
magicians = ['alice', 'david', 'carolina']  
for magician in magicians:  
    print(magician)
```

## Making Numerical Lists

### Using the range() function

### Using range() to Make a List of Numbers
`numbers = list(range(1, 6))`


### List Comprehensions
```python
squares = [value**2 for value in range(2, 11)]  
print(squares)
```

## Working with Part of a List
### Slicing a List
```python
players = ['charles', 'martina', 'michael', 'florance', 'eli']  
print(players[-3:])
```

### Looping Through a Slice
- **Copying a List**
	- To copy a list, you can make a slice that includes the entire original list by omitting the first index and the second index([:]) 
```python
my_food = ['pizza', 'falafel', 'carrot cake']  
friend_food = my_food[:]  
  
my_food.append('cannoli')  
friend_food.append('ice cream')  
  
print("My favorite foods are: ")  
print(my_food)  
  
print("\nMy friend's favorite foods are: ")  
print(friend_food)
```
- friend_food = my_food와는 다릅니다.
	- 똑같은 데이터를 참조합니다. 

## Tuples
- Python refers to values that can't change as immutable, and an immutable list is called **tuple** 
- if you want to define a tuple with one element, need to include a trailing comma
	- `my_t = (3,)`

### Writing Over a Tuple
- Although you can't modify a tuple, you can assign a new value to a variable tha represents a tuple. 

```python
dimensions = (10, 20)  
print("Original dimensions: ")  
for dimension in dimensions:  
    print(dimension)  
  
dimensions = (20, 30)  
print("\nModified dimensions: ")  
for dimension in dimensions:  
    print(dimension)
```

## Styling Your code 
- 