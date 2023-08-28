1. import random 
x = random.randint(1,100)
userinput = int(input("Enter the number b/w 1 to 100:\n"))
print(x)
print(userinput)
if x > userinput:
    print("Computer won\n")
elif x == userinput:
    print("Tie\n")
else:
    print("You won\n")


2.  import random
count = 0 # computer
count1 = 0 # user
a = int(input("How many times you want to play the game:\n"))
for i in range(1,a+1):
    gamelist = ['rock','paper','scissor']
    z = random.choice(gamelist)
    user = input("Enter either rock or paper or scissor:")
    print("computer=",z)
    print("you=",user)
    if (z == "rock" and user == "scissor"):
    #print("Computer won\n")
     count+= 1
    elif (z == "rock" and user == "paper"):
    #print("You won\n")
     count1+= 1
    elif (z == "paper" and user == "rock"):
    #print("Computer won\n")
     count+= 1
    elif (z == "paper" and user == "scissor"):
    #print("You won\n")
     count1+= 1
    elif (z == "scissor" and user == "paper"):
    #print("Computer won\n")
     count+= 1
    elif (z == "scissor" and user == "rock"):
    #print("You won\n")
     count1+= 1
    elif (z == "user"):
    #print("Tie")
     break
print("Computer score = ",count)
print("Your score = ",count1)
if count > count1:
    print("Computer won\n")
    print("Better luck next time....!")
elif count < count1:
    print("You won\n")
else:
    print("Tie")
print("Bye.....!")