# Simple Restaurant Ordering System (no symbols)

menu = {
    1: ("Biryani", 250),
    2: ("Karahi", 800),
    3: ("Burger", 300),
    4: ("Pizza", 1200),
    5: ("Cold Drink", 80),
    6: ("Tea", 50)
}

orders = []

def show_menu():
    print("\nMenu")
    for num, (item, price) in menu.items():
        print(f"{num}. {item} - Rs.{price}")
    print("0. Finish order")

def take_order():
    while True:
        show_menu()
        choice = input("Choose item number: ")
        if not choice.isdigit():
            print("Please enter a number")
            continue

        choice = int(choice)
        if choice == 0:
            break
        if choice in menu:
            qty = input("Enter quantity: ")
            if qty.isdigit():
                qty = int(qty)
                orders.append((menu[choice][0], menu[choice][1], qty))
                print(f"{qty} x {menu[choice][0]} added")
            else:
                print("Invalid quantity")
        else:
            print("Invalid item number")

def show_bill():
    print("\nBill")
    total = 0
    for name, price, qty in orders:
        item_total = price * qty
        total += item_total
        print(f"{name} x {qty} = Rs.{item_total}")
    print("---------------")
    print(f"Total: Rs.{total}")
    print("---------------")

def main():
    print("Welcome")
    take_order()
    show_bill()
    print("Thank you")

if __name__ == "__main__":
    main()
# Hotal-menu-system
