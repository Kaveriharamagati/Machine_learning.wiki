1.  #Adding elements to the dictionary
dict1 = {}
print(dict1)
dict1[0] = 'Subbi'
dict1[1] = 'Yashi'
dict1[2] = 15
print(dict1)
dict1[3] = 'Subbi'
print(dict1)
#Adding set of values
dict1['ages'] = 10,20,30
print(dict1)

2. #Dictionary
#unordered,unchangeable,duplicates not allowed
#accessing the dictionary values
dict1 = {"name":"Kaveri","Age":20,"year":2021,"USN":"01FE21BEI055"}
print(type(dict1))
print("printing student data....")
print("name : %s"% dict1["name"])
print("Age  : %d"% dict1["Age"])
print("year : %d"%dict1["year"])
print("USN  : %s"%dict1["USN"])