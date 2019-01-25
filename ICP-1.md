## NAME - SAI DIVYA CHENNUPATI

## PARTNER NAME - NITEESHA KOTHINTI

## AIM

To solve the following questions
1. State differences between Python 2 and Python 3 version.
2. To write a python program to print reverse of a string.
3. To write a program that accepts a sentence and prints the number of letters, words and digits in sentence.

## SOLUTIONS

## 1. Differences between python 2 and python 3

Python 2
1) In default, strings are stored in the form of ASCII
2) The print statement in python 2 is as follows:
   Print ”python class”
3) There is no ‘as’ keyword in error handling statements in python 2.


Python 3
1) In default, strings are stored in the form of Unicode.
2) The print statement in python 3 is as follows:
Print (“python class”)
3) In python 3, we use ‘as’ keyword in error handling statements.

try: 
     trying_to_check_error 

except NameError as err:   In this statement, as keyword is required in python 3.

     print (err, 'Error Caused')


## 2. Python program to print reverse of a string

num = int(input("enter the number: "))

rev=0

while(num>0):

    rem = num%10

    rev = (rev*10)+rem

    num = num//10

print("reverse of the number is: " ,rev)

# Screenshots for code and output

![](https://github.com/saidivyachennupati/Python-ICP/blob/master/ICP%201/Documentation/reverse%20code.jpg?raw=true)

![](https://github.com/saidivyachennupati/Python-ICP/blob/master/ICP%201/Documentation/reverse%20output.jpg?raw=true)

## 3. Program that accepts a sentence and prints the number of letters, wordsand digits in Sentence.

def main():

    sentence = input("Enter a sentence:")

    wordCount = len(sentence.split())

    dig = letter = 0

    for c in sentence:

        if c.isdigit():

            dig = dig + 1

        elif c.isalpha():

            letter = letter + 1

        else:

            pass

    print("Letters", letter)

    print("Digits", dig)

    print("words: %s"% wordCount)

main()

### Screenshots for code and output

![](https://github.com/saidivyachennupati/Python-ICP/blob/master/ICP%201/Documentation/count%20code.JPG?raw=true)

![](https://github.com/saidivyachennupati/Python-ICP/blob/master/ICP%201/Documentation/count%20output.JPG?raw=true)

## REFERENCES

* https://www.geeksforgeeks.org/important-differences-between-python-2-x-and-python-3-x-with-examples/

* https://learntocodewith.me/programming/python/python-2-vs-python-3/

* www.w3schools.com




