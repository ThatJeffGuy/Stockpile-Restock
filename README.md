# Stockpile, restock edition

A World of Warcraft **Forever** addon that keeps your bags and your bank topped up. Set how many of each item you want to carry and how many to keep in the bank. Stockpile then moves items to and from the bank, buys from vendors and looks up the rest on the auction house.

This is a changed copy of [Stockpile 1.1.1 by jonlipin](https://github.com/jonlipin/stockpile). The window, the bank mover and the styles are his work. This version is separate from his, so please report problems with it here and not to him.

## What this version adds

- **Max in bank:** a second target per item. Surplus is deposited up to that number and the rest stays in your bags.
- **Vendors:** tick Vendor on an item and it is bought when you open a merchant that sells it. With Bank and Deposit extra ticked, it also buys what your bank is short of and reminds you to visit a bank.
- **Auction house:** the Restock button searches for everything you are short of, with the amounts filled in, and shows an estimated cost. You confirm each purchase yourself. Needs [Auctionator](https://www.curseforge.com/wow/addons/auctionator).
- **Ammo** goes into the quiver before normal bags.
- **Baganator:** Stockpile waits while Baganator sorts, so the two never move the same items at once.

## Install

1. Download `Stockpile.zip` from the [latest release](../../releases/latest).
2. Unzip it into `World of Warcraft/_forever_/Interface/AddOns/`. You should end up with an `AddOns/Stockpile` folder.
3. Restart the game, or type `/reload`.

It uses the same folder name as the original Stockpile, so it replaces it. Your list is kept.

## Use

Type `/stockpile` to open the list and drag items in. For each item, set **Max carried** and **Max in bank**, then tick where it may come from: Vendor, Bank, Guild or AH. **Deposit extra** sends the surplus to the bank.

New items start with only Bank ticked, so nothing is bought until you tick Vendor or AH.

- Opening your bank or a vendor restocks automatically. Hold Shift as it opens to skip that visit, or turn it off at the bottom of the window.
- Vendor purchases happen without asking, for items with Vendor ticked.
- The estimated auction cost uses the lowest price Auctionator last saw. Large amounts can cost more. `+ ?` means an item has no known price yet.

| Command | What it does |
|---|---|
| `/stockpile` | open the list |
| `/stockpile now` | restock from whatever window is open |
| `/stockpile style` | change the window style |
| `/stockpile help` | all commands |

## License

MIT, see [LICENSE](LICENSE). Original work copyright jonlipin.
