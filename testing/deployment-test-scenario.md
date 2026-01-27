# Post-Deployment Test Scenario (Beta 1.0)

This document outlines the manual validation steps for the recently built and deployed modules.

## Prerequisites
- **Server**: Local Hytale Server (running the deployed mods)
- **Clients**: 2 Players (Player A and Player B) for full interaction testing.
- **Environment**: Creative or Survival mode (Survival recommended for data persistence checks).

## 1. System Health Check
*Goal: Ensure all mods loaded correctly.*

1. **Join the Server**.
2. **Check Logs/Console**: Ensure no "Critical Error" or "Failed to bind" messages appeared during startup.
3. **Verify UI**:
   - Check if the **Quest Tracker UI** is visible (likely on the right side of the screen).
   - Check if **Passive Skill Tree** UI opens (Try pressing `P` or generic menu keys).
   - Check if **Minimap** (if applicable) or other HUD elements are present.

## 2. Marketplace System
*Goal: Validate economy, trading, and auctions.*

### A. Currency
1. **Check Balance**: 
   - Run `/balance`
   - _Expected_: Shows 0 or a starting amount.

### B. Peer-to-Peer Trading
1. **Initiate Trade**:
   - Player A targets Player B.
   - Run `/trade <PlayerB_Name>`.
   - _Expected_: Player B receives a notification/message.
2. **Accept Trade**:
   - Player B runs `/tradeaccept` (or clicks prompt).
   - _Expected_: Trade UI opens for both players.
3. **Exchange Items**:
   - Player A puts an item (e.g., Dirt Block) in the trade window.
   - Player B puts an item (e.g., Stone Block) in the trade window.
   - Both players click "Lock" / "Accept".
   - _Expected_: Trade completes, items swapped.

### C. Auction House
1. **List Item**:
   - Hold an item in main hand (e.g., Iron Sword).
   - Run `/auction sell <price>`. (e.g., `/auction sell 100`)
   - _Expected_: Message "Item listed for 100 coins". Item removed from inventory.
2. **View Listings**:
   - Run `/auction list`.
   - _Expected_: UI or Text List showing the Iron Sword.
3. **Buy Item (Player B)**:
   - Run `/auction list`.
   - Find the auction ID (if text-based) or click the item (if UI).
   - Run `/auction buyout <id>`.
   - _Expected_: Item received, currency deducted.
4. **Verify Balance**:
   - Player A: `/balance` (Should have +100 coins).
   - Player B: `/balance` (Should have -100 coins).

## 3. Housing System (Skyland)
*Goal: Validate personal instance creation and visiting.*

1. **Create Island**:
   - Run `/createSkyland` or interact with the "Housing Vendor" NPC if spawned.
   - _Try Command_: `/house create` or `/is create` (if alias exists - check `/help`).
   - _Alternative_: Trigger function via code if no command exists yet.
   - _Expected_: Teleport to a new void world/island.
2. **Visit Friend (Player B)**:
   - Run `/visitSkyland <PlayerA_Name>` or `/house visit <PlayerA_Name>`.
   - _Expected_: Teleport to Player A's island.

## 4. Mount Taming System
*Goal: Validate entity interaction and persistence.*

1. **Find Creature**: Spawn or find a wolf, horse, or bear.
2. **Tame**:
   - Target the creature (within 5 blocks).
   - Run `/tame`.
   - _Expected_: "Taming attempt..." followed by Success/Fail message.
3. **Mount**:
   - Right-click the tamed creature.
   - _Expected_: Player mounts the creature.
4. **Commands**:
   - Run `/mounts` to see list of owned pets.
   - Try `/callmount <id>` if you wander away.

## 5. Character & Races
*Goal: Validate racial traits.*

1. **Race Selection**:
   - If not prompted on join, look for a "Race Manager" NPC or command.
   - _Expected_: Ability to select Elf, Dwarf, Human, etc.
2. **Trait Test**:
   - If **Elf**: Check for higher jump height or speed.
   - If **Dwarf**: Check mining speed (if implemented).

## Troubleshooting
- **Command Not Found**: Check if the user has OP permissions (`/op <name>`).
- **UI Not Opening**: Ensure client-side mod assets are loaded.
- **Teleport Failures**: Check server console for "World not loaded" errors.
