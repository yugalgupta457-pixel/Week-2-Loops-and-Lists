# Multiplication Table Using For Loop
num = int(input("Enter a number: "))
print("Multiplication Table of", num)
for i in range(1, 11):
    print(num, "x", i, "=", num * i)


# Find the topper
highest = max(marks)
topper = names[marks.index(highest)]
lowest = min(marks)
lowest_student = names[marks.index(lowest)]
average = sum(marks) / len(marks)
count = 0
for mark in marks:
    if mark > average:
        count += 1
print("Topper:", topper, "-", highest, "marks")
print("Lowest Scorer:", lowest_student, "-", lowest, "marks")
print("Class Average:", average)
print("Students Above Average:", count)

# Guess the Number Game

import random
number = random.randint(1, 100)
tries = 0
guess = 0
print("Welcome to the Guess the Number Game!")
print("Guess a number between 1 and 100")
while guess != number:
    guess = int(input("Enter your guess: "))
    tries += 1
    if guess > number:
        print("Too high!")
    elif guess < number:
        print("Too low!")
    else:
        print("Congratulations! You guessed correctly!")
        print("Total tries:", tries)
