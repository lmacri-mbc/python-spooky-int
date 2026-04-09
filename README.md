<h1>Spooky House Escape - Interactive Adventure</h1>
<h2>How This Version Works</h2>
✔ Health Points – If the player’s HP reaches 0, they lose.<br>
✔ Ghost Attacks – Randomly appear and reduce HP.<br>
✔ Inventory System – The player can collect a key and use it later.<br>
✔ Replay Feature – Players can retry the game.<br>


<br>Step 1: Import Modules
We need random for unexpected events.
import random

<br>Step 2: Define Game Functions
Function: Display Health
This function keeps track of the player’s health.
def show_health(health):
    print(f"\n❤️ Health: {health}/100")
Function: Random Ghost Attack
Sometimes, a ghost attacks the player!
def ghost_attack(health):
    if random.randint(1, 3) == 1:  # 33% chance of attack
        print("\n👻 A ghost appears and attacks you!")
        damage = random.randint(10, 30)
        health -= damage
        print(f"You lose {damage} HP!")
    return health

<br>Step 3: Create the Main Game Function
This function runs the game and lets the player explore the spooky house.
def play_game():
    health = 100  # Player starts with full health
    inventory = []  # Store collected items

    print("\n🎃 Welcome to the Spooky House! 🎃")
    print("You enter a spooky house. It's dark and silent... except for", random.choice(["a whisper", "a creaky door", "footsteps behind you"]))
    show_health(health)

    print("\nYou see two doors: one RED and one BLUE.")
    choice1 = input("Which door do you choose? (red/blue) ").lower()

    # RED Door Path
    if choice1 == "red":
        health = ghost_attack(health)
        if health <= 0:
            print("👻 The ghost got you! GAME OVER!")
            return

        print("\nThe red door creaks open... You see a dusty staircase or a dark hallway.")
        choice2 = input("Do you go UP the stairs or into the HALLWAY? (up/hallway) ").lower()

        if choice2 == "up":
            print("\nYou reach the attic and find a locked window. You need a key!")
            if "key" in inventory:
                print("You use the key and escape! 🎉")
            else:
                print("You don’t have the key. A ghost appears... GAME OVER! 👻")
        else:
            print("\nThe hallway leads to an old table with a key on it.")
            inventory.append("key")
            print("You take the key! But suddenly, the lights go out... 👻")

    # BLUE Door Path
    elif choice1 == "blue":
        health = ghost_attack(health)
        if health <= 0:
            print("👻 The ghost got you! GAME OVER!")
            return

        print("\nThe blue door leads to a basement. It's cold and smells old.")
        choice2 = input("Do you check the SHELVES or look behind the CURTAIN? (shelves/curtain) ").lower()

        if choice2 == "shelves":
            print("\nYou find a flashlight and a hidden door!")
            print("You use the secret passage and escape! 🎉")
        else:
            health = ghost_attack(health)
            if health <= 0:
                print("👻 The ghost got you! GAME OVER!")
                return
            print("\nA ghost appears and traps you forever! GAME OVER! 👻")

    else:
        print("\nYou stand frozen in fear... Something grabs you! GAME OVER! 👻")

    # Ask the player if they want to try again
    restart = input("\nDo you want to play again? (yes/no) ").lower()
    if restart == "yes":
        play_game()
    # Start the game
    play_game()

<h2>Student Challenges</h2>
🎭 Make it harder! Add more choices and surprises.<br>
🔦 More items! Let the player find potions to restore health.<br>
👁 More randomness! Sometimes, the ghost could help instead of attack.<br>


