1.  # program to check whether the given number is prime or not if not prime whenter the it is divisible by 3,7,9,11
a = int(input("Enter the number to check whether it is prime or not:\n"))
if a == 0 :
    print("The number is prime:\n")
elif a == 1:
    print("The number is prime\n")
elif a % 2 == 0:
    print("The number is not prime number\n")
else:
    print("The number is prime\n")
    if a % 3 == 0:
        print("yes")
    elif a % 7 == 0:
        print("yes")
    elif a % 9 == 0:
        print("yes")
    elif a % 11 == 0:
        print("yes")
    else:
        print("no")
    

2. #String is pallindrome or not
string = str(input("Enter the word to check whether it is pallindrome or not:\n"))
a = string[::-1]
if string == a:
    print("Pallindrome\n")
else:
    print("NOt pallindrome")
    

3. list1 = []
for i in range(1,10):
    a = int(input("Enter the elements:\n"))
    if i%2 == 0:
        print("Even")
    else:
        print("Odd")
    