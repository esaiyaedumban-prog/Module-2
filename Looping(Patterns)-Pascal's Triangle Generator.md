# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```
n = int(input("Enter number of rows: "))

for i in range(n):
    for j in range(n - i - 1):
        print(" ", end="")

    for j in range(i + 1):
        num = 1
        for k in range(j):
            num = num * (i - k) // (k + 1)

        print(num, end=" ")

    print()
```

## Sample Output
<img width="255" height="172" alt="image" src="https://github.com/user-attachments/assets/a31383f2-9a26-41f6-a0f8-bdee0972b669" />

## Result
Thus, the Python program to generate Pascal's Triangle using looping statements was successfully executed and verified.
