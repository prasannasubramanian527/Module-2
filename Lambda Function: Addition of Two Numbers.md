# Lambda Function in Python: Addition of Two Numbers

## ðŸŽ¯ Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## ðŸ§  Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## ðŸ§¾ Program

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
f = lambda a, b: a + b
print("Sum:", f(a, b))
```

## Output

```
Enter first number: 12
Enter second number: 8
Sum: 20
```

## Result
Thus, the Python program to add two numbers using a lambda function was executed successfully and the output was verified.
