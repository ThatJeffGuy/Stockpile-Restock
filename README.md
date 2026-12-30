# Stockpile, our version

Changed copy of Stockpile 1.1.1 (github.com/jonlipin/stockpile, commit 7984002, MIT, see LICENSE).

- Vendor buying is per item and off for new items; the gold reserve is removed.
- "Max carried" (was Want) and "Max in bank": surplus is deposited only up to the bank limit, the rest stays in the bags.
- AH source: searches the missing amounts through Auctionator, each purchase is confirmed there.
- New items start with Bank ticked. Automatic guild bank use starts off.
- Ammo goes into the quiver before normal bags.

The Titan button is Restock.lua in Rogan Preferences.
