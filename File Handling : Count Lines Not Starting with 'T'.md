# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
count = 0

with open("story.txt", "r") as file:
    for line in file:
        if not line.startswith('T'):
            count += 1

print("Number of lines not starting with T:", count)
```
## Output
story.txt:
```
The sun rises in the east.
A bird is flying.
Trees provide fresh air.
Python is easy to learn.
The sky is blue.
```
Output:  
<img width="326" height="30" alt="image" src="https://github.com/user-attachments/assets/474a39dc-6309-4052-bd4e-7e2aad8a7e2c" />

## Result
Thus, the Python program to count the number of lines in ```story.txt``` that do not start with the alphabet '```T```' was successfully executed and the output was verified.
