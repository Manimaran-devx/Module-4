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
dict1 = {'c': 30, 'a': 10, 'b': 20}

print("Original Dictionary:", dict1)

sort_key = dict(sorted(dict1.items()))
print("Sorted by Keys:", sort_key)

sort_value = dict(sorted(dict1.items(), key=lambda item: item[1]))
print("Sorted by Values:", sort_value)
```

## Sample Output
<img width="1528" height="575" alt="image" src="https://github.com/user-attachments/assets/518d4980-b876-447a-b42f-bfcec84788ec" />

## Result
Thus, the Python program to sort a dictionary by keys and values was executed successfully.

