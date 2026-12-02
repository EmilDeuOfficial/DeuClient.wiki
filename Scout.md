# Scout

When a server lets you open another player's inventory (for example with `/invsee`), Scout shows a card next to it with:

- End crystals, totems and experience bottles
- Optional extras such as golden apples, ender pearls and obsidian
- The weakest armor piece

Scout only reads the inventory the server has already opened for you. It cannot look into inventories on its own.

The card sits left of the inventory. With the recipe book open it moves to the right side, below the effect boxes, and gets smaller on narrow windows.

## When the card appears

- **Only /invsee** (default): after one of the commands `invsee`, `openinv`, `oi`, `inv`, `invs`, `inventorysee`, `einsehen`, or when the window title looks like an inventory view
- **Every container**: for any container

Config file: `config/glassscout.json` (the command list can be extended there).

Check the rules of your server before using client features.
