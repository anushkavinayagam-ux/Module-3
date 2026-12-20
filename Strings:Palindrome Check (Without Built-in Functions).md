# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program

```
s = "google"

rev = s[::-1]

if s == rev:
    print("The string is a Palindrome")
else:
    print("The string is not a Palindrome")
```

## Output
<img width="886" height="132" alt="image" src="https://github.com/user-attachments/assets/1edb7475-dab3-4618-8bea-5345a81ca36f" />

## Result
Thus, the Python program to check whether the string "google" is a palindrome using string slicing was successfully executed, and the output was verified.
