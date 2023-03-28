Welcome to the basic-calculator wiki!
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b

This code defines four basic arithmetic functions: add, subtract, multiply, and divide. 
The add function returns the sum of two numbers, the subtract function returns the difference, the multiply function returns the product, and the divide function returns the quotient. 
If the second argument to divide is zero, it raises a ValueError to indicate that division by zero is undefined.