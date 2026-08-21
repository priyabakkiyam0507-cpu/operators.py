#comparison operator
a = 100
b = 50
print (a==b)
print (a!=b)
print (a>b)
print (a<b)
print (a>=b)
print (a<=b)

#Logical operator

# AND operator
print (a>=40 and a<=80)

# OR operator
print (a<40 or a>80)

# NOT operator
print (not(a>=40))

# Bitwise operator

a=10
b=3
print(a & b)
print(a | b)
print(a ^ b)
print(~a)
print(a<<1)
print(a>>1)

#Membership operator

fruits = [" apple "," banana "," mango "]
print ("apple" in fruits)
print ("grapes" in fruits)
print ("grapes" not in fruits)

# Identity operator

a = [10, 20, 30]
b = a
c = [10, 20, 30]

print(a is b)
print(a is c)
print(a is not c)
