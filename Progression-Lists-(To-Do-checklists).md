# Progression Checklist
## Initial Game creation setup
* Create a board class that will be the backbone for the game
  * Board must be able to contain tiles
  * Board must have knowledge of revealed tiles, hidden tiles, and bombs
  * Board must be able to be scanned to determine win/lose conditions
  * Board must be able to access tiles and reveal/flag them
* Create a Tile (Cell)
  * Cells must have values able to be set (like bomb number or empty)
  * Cells must have the ability to toggle visibility (mostly for revealing)
  * Cells must have the ability to toggle flagged state (and not reveal if flagged)
