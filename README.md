# MD-Ashif-shah
import random

char="abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890"
password=""
length=int(input("Enter length of password: "))

for i in range(length):
    password+=random.choice(char)

print("Generated password: ", password)
