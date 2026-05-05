# Power-of-Four
n = int(input("Enter any integer: ")) 
if n <= 0:
   print("False")
elif n == 1: 
    print("True") 
else: 
   i = 0
   while 4**i <= n: 
      if n == 4**i: 
        print("True") 
        break 
      i+= 1 
   else:
         print("False")
