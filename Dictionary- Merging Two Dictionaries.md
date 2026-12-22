## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
def merge():
    dict1 = {'a': 1, 'b': 2, 'c': 3}
    dict2 = {'d': 4, 'e': 5, 'c': 6}

    merged_dict = {**dict1, **dict2}

    print("Merged Dictionary:", merged_dict)

merge()
```
## Output
<img width="641" height="42" alt="image" src="https://github.com/user-attachments/assets/2b007867-ffbe-4137-b230-9d1d9e99eaf2" />

## Result
Thus, the Python program to merge two dictionaries using the `**` unpacking operator was successfully executed and the output was verified.
