# my-first-project index.html
import random

def play_game():
    secret_number = random.randint(1, 20)
    attempts = 0
    print("Welcome! I'm thinking of a number between 1 and 20.")

    while True:
        guess = input("Take a guess: ")
        
        if not guess.isdigit():
            print("Please enter a valid number.")
            continue

        guess = int(guess)
        attempts += 1

        if guess < secret_number:
            print("Too low! Try again.")
        elif guess > secret_number:
            print("Too high! Try again.")
        else:
            print(f"You got it in {attempts} tries! The number was {secret_number}.")
            break

if __name__ == "__main__":
    play_game()
