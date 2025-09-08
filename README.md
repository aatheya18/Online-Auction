# Online-Auction-System

This Java-based online auction system is a simplified, yet robust, application that models the core mechanics of an auction using object-oriented principles. Developed to showcase key OOP concepts such as inheritance, encapsulation, and polymorphism, this project simulates a virtual auction environment where sellers can list items and bidders can compete to win them. The system handles bidder and item data, manages the bidding process, and announces the winners.

# Features
Object-Oriented Design: Utilizes classes like Information, Item, Bidder, Seller, and Bid to represent real-world entities and their interactions.
- Inheritance: The Bidder and Seller classes inherit from a base Information class, which holds common attributes like name and country, demonstrating an "is-a" relationship.
- Encapsulation: Each class encapsulates its data and behavior, ensuring a modular and maintainable codebase.
- File I/O: Reads bidder and product data from bidder.txt and products.txt files, making the system dynamic and easy to update.
- Simulated Bidding Process: A console-based bidding simulation allows bidders to participate in rounds, with the item's price increasing until a single winner remains.
- Error Handling: Robust try-catch blocks are implemented to handle potential exceptions like IOException and NumberFormatException, preventing program crashes.
- Realism: Thread.sleep() is used to create pauses in the console output, simulating the natural flow of a live auction.

# Technical Overview
Class Structure
- Information: The base class for all people-related entities. It contains basic details like name, age, gender, and country.
- Item: Represents an item up for auction, with properties like name and basePrice. This class extends Information to provide a clear, if simplified, representation of an item, though with default values for people-specific attributes.
- Bidder: A participant in the auction. This class inherits from Information and can increase an item's value and collect items they have won.
- Seller: An entity that lists items for sale. It manages a collection of products for bid and a map to track sold items and their respective winners.
- Bid: A simple class to represent a bid amount, designed to be easily extendable with additional details like timestamps.

--> Main Logic (AuctionSystem.java)
The AuctionSystem class orchestrates the entire process. It initializes the Seller and Bidder objects, loads data from the text files, and runs the bidding simulation.
- Initialization: Creates a Seller object and loads Bidder and Item data from bidder.txt and products.txt.
- Auction Start: Greets the user and displays a list of available items.
- Bidding Rounds: For each selected item, a bidding process begins.
- Interested bidders are identified.
- Bidders are prompted to increase the item's price by a fixed amount (1000 units).
- Bidders who decline are removed from the current round.
- The process repeats until only one bidder remains, who is declared the winner.

Conclusion: The system displays a summary of all sold items and the name of the winning bidder for each.
