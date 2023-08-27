1. numbers = [1,2,3,4,5,1,2,3]
print(numbers)
print(len(numbers))
key = input("Enter the number to count the occurence:\n")
print(numbers.count(1))

2. from array import *
array_num = array('i', [1, 3, 5, 7, 9])
print("Original array: "+str(array_num))
print("Current memory address and the length in elements of the buffer: "+str(array_num.buffer_info()))
print("The size of the memory buffer in bytes: "+str(array_num.buffer_info()[1] * array_num.itemsize))

3. import numpy as np
a = [1,2,3,4,5]
b = [1,2,3,4,5]
print(len(a))
print(len(b))
c = np.array(a)
d = np.array(b)
if a == b:
    print("Arrays are equal\n")
else:
    print("Arrays are not equal\n")