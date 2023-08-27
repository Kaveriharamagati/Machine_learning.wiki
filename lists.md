1. list = ['kaveri','haramgatti','Soumya','hooli',2003,1985,-8.236]
list1 = ['2000']
list2 = list + list1
print(list2)
print(type(list2))
print(list2[2])
list2.append("kaveri")
print(list2)

2. #add elements to a list
#Using append()
numbers = [10,30,40,50]
print("Before Append:",numbers)
#using append method
numbers.append(56)
print("After append:",numbers)
numbers.append("abcd")
print("After append:",numbers)
numbers.append("abcd")
print("After append:",numbers)

3.#add elements to a list
#using extend()
numbers  = [1,2,3]
even_numbers = [4,8,6]

# add elements of even_numbers to the numbers list
even_numbers.extend(numbers)
print("List after append:",even_numbers)

4. #insert operation
#Using insert()
numbers = [10,20,30,40]
#insert an element at index 1 (second position)
numbers.insert(3,"abcd")

print(numbers) #[10,20,30,40]
print(len(numbers))


5. #Updating lists
list = ['physics','chemistry',2200,2000]
print("value available at index 2:")
print(list)
print (list[2])
list[2] = 2001
print("New value available at index 2:")
print(list[2])
print(list)

6.#deleting list elements
list1 = ['kaveri','Subbi','yashi',1955,2003]
print (list1)
del list1[2]
print("After deleting value at index 2")
print(list1)

7. #read the input from user
#Using append()
a = input("Enter the data:\n")
b = input("Enter the data :\n")
c = input("Enter the data :\n")
numbers = [a,b,c]
print(numbers)
d = input("Enter the data :\n")
numbers.append(int(d))
print(numbers)

8. emp = ["john",102,"USA"]
dep1 = ["cs",10]
dep2 = ["it",11]
HOD_CS = [10,"Mr. holding"]
HOD_IT = [10,"Mr. bewon"]
print("Printing employ data....")
print("Name :",emp[0], "ID :", emp[1], " Country: ",emp[2])
print("printing departments...")
print("Department 1:")
print("Name:", dep1[0], "ID:", dep1[1])
print("Department 2:")
print("Name:", dep1[0], "ID:", dep1[1])
print("HOD details...")
print("CS HOD Name:",HOD_CS[1],"ID:", HOD_CS[0])
print("IT HOD Name:" ,HOD_IT[1],"ID:" ,HOD_IT[0])
print(type(emp))
print(type(dep1))
