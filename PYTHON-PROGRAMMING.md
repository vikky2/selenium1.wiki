########### LOOPS
1.) WHILE LOOP


Eg.- 
i=0
while(True):
    if i+1<5:
        i=i+1
        continue
    print(i+1, end="")
    if(i==44):
        break
    i=i+1

## Operators in Python
“Operators in Python can be defined as symbols that assist us to perform certain operations. The operations could be between variable and variable, variable and value, value and value”
Types of Operator:-
1.) Arithmetic Operators
2.) Assignment Operators
3.) Comparison Operators
4.) Logical Operators
5.) Identity Operators
6.) Membership Operators
7.) Bitwise Operators

Arithmetic Operators:

            Basic mathematical operations such as addition, multiplication, subtraction, division, etc. are performed with the help of arithmetic Operations. It contains nearly all operations that we can perform with the help of a calculator. Symbols for such operators include *, /, %, -, //, etc.

           

Assignment Operators:

            The assignment operator is used to assign values to a variable. In some cases, we have to assign a variable’s value to another variable, in such cases the value of the right operand is assigned to the left operand. One of the basic signs from which we can recognize an assignment operator is that it must have an equal-to(=) sign. Some commonly used assignment operators include +=, -=, /=, etc.

 

Comparison Operators:

            They are also known as relational operators. They compare the values on either side of the operator and decide the relation among them. Commonly used comparison operators include ==, >, < , >=,etc.

 

Logical Operators:

            Logical operators perform logical AND, OR and NOT, operations. They are usually used in conditional statements to join multiple conditions. AND, OR and NOT keywords are used to perform logical operations.

 

Identity Operations:

            Identity operator checks if two operands share the same identity or not, which means that they share the same location in memory or different. “is” and “is not” are the keywords used for identity operands.

 

Membership Operands:

            Membership operand checks if the value or variable is a part of a sequence or not. The sequence could be string, list, tuple, etc. “in” and “not in” are keywords used for membership operands.

 

Bitwise Operand:

            Bitwise operands are used to perform bit by bit operation on binary numbers. First, we have to change the format of the number from decimal to binary and then compare them using AND, OR, XOR, NOT, etc.

# list1 = [ ["Harry", 1], ["Larry", 2],
#           ["Carry", 6], ["Marie", 250]]
# dict1 = dict(list1)
#
# for item in dict1:
#     print(item)
# for item, lollypop in dict1.items():
#     print(item, "and lolly is ", lollypop)
items = [int, float, "HaERRY", 5,3, 3, 22, 21, 64, 23, 233, 23, 6]

for item in items:
    if str(item).isnumeric() and item>=6:
        print(item)







