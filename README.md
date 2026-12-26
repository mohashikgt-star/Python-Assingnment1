# PYTHON ASSIGNMENT 1
# DATA STRUCTURES - STRINGS & TUPLES

# SECTION 1: STRING CONCATENATION
string1 = "Hello "
name = input("Ashik ")

result = string1 + name
print(result)

string3 = ", welcome to Python programming"
final_result = result + string3

print(final_result)

# SECTION 2: STRING SLICING AND INDEXING
text = "Hello Ashik, welcome to Python programming"

print(text[0])
print(text[-1])
print(text[:5])
print(text[-11:])
print(text[::-1])
print(text[23:29])

# SECTION 3: STRING METHODS
strM = "Python beginner tutorial"

print(strM.upper())
print(strM.lower())
print(strM.capitalize())
print(strM.count('t'))
print(strM.replace("Python", "Machine Learning"))

# SECTION 4: TUPLES
t1 = (10, 20, 30)
t2 = (40, 50, 60)

# a. Concatenate tuples
t_combine = t1 + t2
print(t_combine)

# b. Repeat elements 3 times
print(t_combine * 3)

# c. Access third element
print(t_combine[2])

# d. Access first three elements
print(t_combine[:3])

# e. Access last three elements
print(t_combine[-3:])

END OF ASSIGNMENT 
