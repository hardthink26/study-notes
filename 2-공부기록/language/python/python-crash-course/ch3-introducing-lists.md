## What is  a List?
- A list is collection of items in a particular order. 

### Index Position Start at 0, Not 1
- Python considers the first item in a list to be at position 0, not position 1. 

### Using Individual Values from a list 

## Modifying, Adding, and Removing Elements
- Most lists you create will be **dynamic**, meaning you'll build a list and then add and remove elements 
### Modifying Elements in a List
- To change an element, use the name of the list followed by the index of the element you want to change, and then provide the new value you want that item to have. 
### Adding Elements to a List
- **Appending Elements to the End of a List**
	- The simplest way to add a new element to a list is to **append** the tiem to the list. 
- **Inserting Elements into a List**
```python 
motorcycles = ['honda', 'yamaha', 'suzuki']  
motorcycles.insert(0, 'ducati')  
print(motorcycles)
```
### Removing Elements from a List
- **Removing an Item Using the del Statement**
```python
motorcycles = ['honda', 'yamaha', 'suzuki']  
del motorcycles[0]  
print(motorcycles)
```
- **Removing an Item Using the pop() method**
```python
motorcycles = ['honda', 'yamaha', 'suzuki']  
popped_motorcycles = motorcycles.pop()  
print(motorcycles)  
print(popped_motorcycles)
```

- **Popping Items from Any Position in a List**
	- You can use pop() to remove an item from any position in a list by including the index of the item you want to remove in parentheses
```python
motorcycles = ['honda', 'yamaha', 'suzuki']  
first_owned = motorcycles.pop(0)  
print(f"The first motorcycle I owned was a {first_owned.title()}")
```

- **Removing an Item by Value**
```python
motorcycles = ['honda', 'suzuki', 'yamaha', 'ducati']  
motorcycles.remove('honda')  
print(motorcycles)
```

## Organizing a List
### Sorting a List permanently with the sort() Method
```python
cars = ['bmw', 'audi', 'toyota', 'subaru']  
cars.sort()  
print(cars)
```

```python
cars = ['bmw', 'audi', 'toyota', 'subaru']  
cars.sort(reverse=True)  
print(cars)
```

### Sorting a List Temporarily with the sorted() Function
- To maintain the original order of a list but present it in a sorted order, using the sorted() function 
```python
cars = ['bmw', 'audi', 'toyota', 'subaru']  
  
print("Here is the sored list:")  
print(sorted(cars))
```

### Printing a List in Reverse Order
- To reverse the original order of a list, use the reverse() method. 
```python
cars = ['bmw', 'audi', 'toyota', 'subaru']  
  
cars.reverse()  
print(cars)
```
- The reverse() method changes the order of a list permanently

### Finding the Length of a List
```zsh
>>> cars = ['honda', 'sabaru']
>>> len(cars)
4 
```

## Avoiding Index Errors when Working with Lists
- 