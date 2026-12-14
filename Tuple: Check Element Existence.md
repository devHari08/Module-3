# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
```
x=(1,2,'a','b','n')
n='n' in x
eight=8 in x

if n:
    print('n is there in the tuple')
    if eight:
        print('8 is there in the tuple')
    else:
        print('8 is not there in the tuple')
else:
    print('n is not there in the tuple')
    if eight:
        print('8 is there in the tuple')
    else:
        print('8 is not there in the tuple')
```
## Output
<img width="256" height="42" alt="image" src="https://github.com/user-attachments/assets/7cc9d7ab-ce81-4d37-b766-d1f0e1d993bc" />

## Result
Successfully wrote a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.
