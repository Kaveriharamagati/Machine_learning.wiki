1. x = input('Enter the operator:\n')
a = input('Enter the value for a:\n')
b = input('Enter the value for b:\n')

if x == 1:
  result = int(a)+int(b)
  print("sum =",result)
else:
  print("Invalid input")

2. a = input("Enter the value for a:\n")
b = input("Enter the value for b:\n")
x = input("Enter the number to perform the operation:\n")

if x == w:
  result = int(a) + int(b)
  print("sum =", result)
elif x == y:
  result = int(a) - int(b)
  print("difference =", result)
elif x == z:
  result = int(a) * int(b)
  print("result =", result)
elif x == d:
  result = int(a) / int(b)
  print("result =", result)
else:
  print("Invalid number\n")