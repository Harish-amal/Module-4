# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
dictionary = {'b': 3, 'a': 2, 'd': 1, 'c': 4}

sort_keys = dict(sorted(dictionary.items()))

sort_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))

print("Original Dictionary:", dictionary)
print("Sorted by Keys:", sort_keys)
print("Sorted by Values:", sort_values)
```
## Sample Output
<img width="1762" height="982" alt="image" src="https://github.com/user-attachments/assets/a6d47f1b-b500-45a2-ab1f-64eae564876f" />

## Result
Thus, the Python program to sort a dictionary alphabetically by keys and values using the sorted() function and lambda expression was executed successfully.
