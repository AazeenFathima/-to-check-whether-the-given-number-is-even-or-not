# -to-check-whether-the-given-number-is-even-or-not

number = input("Enter a number: ")
x = int(number) % 2

if x == 0:
    print("The number is Even")
else:
    print("The number is Odd")

"""
Sample Output:

Enter a number: 8
The number is Even

Enter a number: 7
The number is Odd
"""
