Python Assignment from PLP
Overview
This script demonstrates basic list operations in Python, including:

Creating an empty list

Appending elements

Inserting an element at a specific position

Extending a list with another list

Removing elements

Sorting a list

Finding the index of a specific value

Steps Performed
Create an empty list

python
Copy
Edit
my_list = []
Append elements 10, 20, 30, and 40

python
Copy
Edit
my_list.append(10)
my_list.append(20)
my_list.append(30)
my_list.append(40)
Insert 15 at the second position (index 1)

python
Copy
Edit
my_list.insert(1, 15)
Extend the list with another list: [50, 60, 70]

python
Copy
Edit
my_list.extend([50, 60, 70])
Remove the last element from the list

python
Copy
Edit
my_list.pop()
Sort the list in ascending order

python
Copy
Edit
my_list.sort()
Find and print the index of the value 30

python
Copy
Edit
index_30 = my_list.index(30)
print("my_list:", my_list)
print("Index of 30:", index_30)
Output
yaml
Copy
Edit
my_list: [10, 15, 20, 30, 40, 50, 60]
Index of 30: 3
