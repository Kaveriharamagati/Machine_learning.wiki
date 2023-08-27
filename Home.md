Codes on lists

1.  #update,remove,discard,add,union operations of sets
set1 = {"red","black","blue"}
print(set1)
set1.add("orange")
print(set1)
set1.add("green")
print(set1)
set1.add("green")
print(set1)
set1.add("violate")
print(set1)
set2 = ("ball","bat")
set1.update(set2)
print(set1)
set1.remove("ball")
print(set1)
set1.discard("bat")
print(set1)
set3 = {"Subbi","Yashi"}
print(set3)
print(set1 | set3)
#intersection operation
set4 = {1,2,3,4}
set5 = {8,9,10}
print(set4 & set5)
print(set4 ^ set5)
print(set4 - set5)


