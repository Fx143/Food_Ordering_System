
# Food Ordering System

A console-based food ordering and delivery tracking application written in Java.
It was built as an Object-Oriented Programming (OOP) project. All prices are in
Bangladeshi Taka (Tk).

## Features

- Register a customer profile (name, Bangladeshi phone number, address) with full input validation
- Browse restaurants and their menus by category (food, drink, dessert)
- Place a delivery order with multiple items and quantities
- Standard delivery (Tk 40 fee) and priority/express delivery with a dedicated rider (Tk 60 fee)
- Apply promo codes to an order
- View and update delivery status
- List all of your orders
- Update your contact information
- Reroute a priority order
- Custom exceptions for invalid input and items not found on a menu

## OOP Concepts Demonstrated

| Concept | Where |
|---|---|
| Encapsulation | `Customer`, `Menu`, `Restaurant` (private fields, validated setters) |
| Abstraction | `Order` (abstract class), `Deliverable` (interface) |
| Inheritance | `DeliveryOrder` extends `Order`; `PriorityDeliveryOrder` extends `DeliveryOrder` |
| Polymorphism | Overridden methods in `DeliveryOrder` and `PriorityDeliveryOrder` |
| Method overloading | `Customer.updateContact(...)`, `Menu.addItem(...)` |
| Custom exceptions | `InvalidInputException`, `ItemNotFoundException` |

## Requirements

- Java Development Kit (JDK) 11 or newer
- A terminal / command prompt

Check your Java version:

```bash
java -version
javac -version
```

## Project Structure

```
FoodOrderingSystem/
├── README.md
├── InvalidInputException.java
├── ItemNotFoundException.java
├── Customer.java
├── Menu.java
├── Restaurant.java
├── Deliverable.java
├── Order.java
├── DeliveryOrder.java
├── PriorityDeliveryOrder.java
└── Main.java
```

## Build Instructions

Open a terminal in the project folder and compile all files:

```bash
javac *.java
```

## Run Instructions

```bash
java Main
```

## How to Use

1. When the program starts, enter your name, phone number (format `01XXXXXXXXX`,
   e.g. `01712345678`) and address to create your profile.
2. Use the main menu:

   ```
   1. Place delivery order
   2. View delivery status
   3. Update delivery status (simulate progress)
   4. List all my orders
   5. Update my contact info
   6. Reroute a priority order
   0. Exit
   ```

3. To order, choose option `1`, pick a restaurant, select items by number,
   enter quantities, and choose standard or priority delivery.
4. Use option `2` or `3` to track and simulate delivery progress.

The program includes two sample restaurants: **Star Kacchi Ghar** and **Burger Hub**.



## Notes

- All source files are in the default package, so compile them together from the same folder.
- Prices and fees are in Bangladeshi Taka (Tk).
