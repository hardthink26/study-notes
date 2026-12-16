## How the input() Function works
- The `input()` function pauses your program and waits for the uset to enter some text.

## Introducing While loops
- The `while`loop runs as long as, or while, a certain condition is true. 

### The while loop in Action 

### Letting the User Choose When to Quit
```python
prompt = "\nTell me something, and I will repeat it back to you:"  
prompt += "\nEnter 'quit' to end the program."  
  
message = ""  
while message != 'quit':  
    message = input(prompt)  
    print(message)
```

### Using a Flag
```python
prompt = "\nTell me something, and I will repeat it back to you:"  
prompt += "\nEnter 'quit' to end the program."  
  
active = True  
  
while active:  
    message = input(prompt)  
  
    if message == 'quit':  
        active = False  
    else:  
        print(message)
```

## Using a while Loop with Lists and Dictionaries

### Moving items from one list to another
```python
unconfirmed_users = ['alice', 'brian', 'candace']  
confirmed_users = []  
  
while unconfirmed_users:  
    current_user = unconfirmed_users.pop()  
  
    print(f"Verifying user: {current_user.title()}")  
    confirmed_users.append(current_user)  
  
print("\nThe following users have been confirmed:")  
for confirmed_user in confirmed_users:  
    print(confirmed_user.title())
```

### Removing All Instances of Specific Values from a List
```python
pets = ['dog', 'cat', 'goldfish', 'cat', 'rabbit', 'cat']  
while 'cat' in pets:  
    pets.remove('cat')  
  
print(pets)
```

### Filling a Dictionary with user Input
```python
responses = {}  
polling_active = True  
  
while polling_active:  
    name = input("\nWhat is your name? ")  
    response = input("Which mountain would you like to climb some day?")  
  
    responses[name] = response  
  
    repeat = input("Would you like to let another person respond? (yes/no) ")  
    if repeat == 'no':  
        polling_active = False  
  
print("\n--- poll Results ---")  
for name, response in responses.items():  
    print(f"{name} would like to climb {response}.")
```