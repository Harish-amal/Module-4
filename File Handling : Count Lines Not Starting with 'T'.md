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

f = open("story.txt", "r")

for line in f:
    if not line.startswith('T'):
        count = count + 1

f.close()

print("Number of lines not starting with T:", count)
```
## Output
<img width="826" height="143" alt="image" src="https://github.com/user-attachments/assets/219a674c-6e4b-465e-99ca-ffd8bae3a816" />
<img width="818" height="57" alt="image" src="https://github.com/user-attachments/assets/8a03cc60-9bba-4327-8885-72162a78cdfa" />

## Result
Thus, the Python program to count the number of lines that do not start with the alphabet 'T' in a text file was executed successfully.
