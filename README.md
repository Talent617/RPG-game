# RPG-game
import random

player = {
    "name": "Adventurer",
    "hp": 100,
    "max_hp": 100,
    "atk": 15,
    "gold": 40,
    "potions": 1,
}

SHOP_ITEMS = {
    "1": {"name": "Health Potion (+30 HP)", "cost": 15},
    "2": {"name": "Sharpen Blade (+5 ATK)", "cost": 25},
}


def visit_shop(player):
    while True:
        print(f"\n=== SHOP | Gold: {player['gold']} | HP: {player['hp']}/{player['max_hp']} | ATK: {player['atk']} | Potions: {player['potions']} ===")
        print("1. Health Potion (+30 HP) - 15g")
        print("2. Sharpen Blade (+5 ATK) - 25g")
        print("3. Leave Shop")

        choice = input("Choose an option: ").strip()
        if choice == "3":
            break
        if choice not in SHOP_ITEMS:
            print("Invalid choice.")
            continue

        item = SHOP_ITEMS[choice]
        if player["gold"] < item["cost"]:
            print("Not enough gold!")
            continue

        player["gold"] -= item["cost"]
        if choice == "1":
            player["potions"] += 1
            print("Bought a Health Potion!")
        elif choice == "2":
            player["atk"] += 5
            print("Attack increased by 5!")


def battle(player, enemy_name, enemy_hp, enemy_atk, gold_reward):
    print(f"\nA wild {enemy_name} appears! (HP: {enemy_hp}, ATK: {enemy_atk})")

    while player["hp"] > 0 and enemy_hp > 0:
        print(f"\nYour HP: {player['hp']}/{player['max_hp']} | Potions: {player['potions']} | {enemy_name} HP: {enemy_hp}")
        action = input("Action: [a]ttack or [h]eal (potion)? ").strip().lower()

        if action == "a":
            dmg = random.randint(player["atk"] - 3, player["atk"] + 3)
            enemy_hp = max(0, enemy_hp - dmg)
            print(f"You strike {enemy_name} for {dmg} damage!")
        elif action == "h":
            if player["potions"] <= 0:
                print("No potions left!")
                continue
            player["potions"] -= 1
            healed = min(30, player["max_hp"] - player["hp"])
            player["hp"] += healed
            print(f"You drink a potion and recover {healed} HP!")
        else:
            print("Enter 'a' or 'h'.")
            continue

        if enemy_hp > 0:
            enemy_dmg = random.randint(max(1, enemy_atk - 2), enemy_atk + 2)
            player["hp"] = max(0, player["hp"] - enemy_dmg)
            print(f"{enemy_name} hits you for {enemy_dmg} damage!")

    if player["hp"] > 0:
        player["gold"] += gold_reward
        print(f"\nVictory! You defeated {enemy_name} and earned {gold_reward} gold.")
        return True

    print("\nYou were defeated...")
    return False


def main():
    enemies = [
        ("Goblin Scout", 45, 8, 20),
        ("Cursed Knight", 75, 13, 35),
        ("Shadow Drake", 110, 17, 60),
    ]

    for name, hp, atk, reward in enemies:
        won = battle(player, name, hp, atk, reward)
        if not won:
            break
        visit_shop(player)

    print(f"\nRun finished! Final Gold: {player['gold']} | Final HP: {player['hp']}/{player['max_hp']}")


if __name__ == "__main__":
    main()