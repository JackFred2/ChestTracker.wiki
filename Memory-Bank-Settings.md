Memory Banks are stored under `<minecraft dir>/chesttracker`, and are composed of two files: the data file (e.g. `New World.nbt`), and a JSON metadata file (`New World.nbt.meta`).

# Settings GUI

![image](https://github.com/JackFred2/ChestTracker/assets/8350692/1126ea68-86b5-4ff5-b710-cc29296eba45)

## Legend

### 1. Memory Bank ID

The ID (filename) of the memory bank. The default formats are:

- Singleplayer: `singleplayer/<world folder name>`
- Multiplayer: `multiplayer/<server ip>`
- Realms: `realms/<encoded realms ID>`
- LAN: `lan/<motd>` - the MOTD is usually the world folder name

The ID is obfuscated by default, so as not to leak the IP or realm ID in the case of screenshots / streaming. You can change this in the global Chest Tracker settings.

### 2. Memory Bank Name

The user-facing name of this memory bank. The default formats are:

- Singleplayer: World name as it displays in the server list
- Multiplayer: Name of the server entry, or 'A Minecraft Server' for direct connections
- Realms: Name of the realm
- LAN: MOTD of the LAN server

### 3. Close

Closes the settings menu without saving, and returns to the previous screen if applicable.

### 4. Settings Categories

Allows you to select a settings category. For more information on each category, see [Settings](Memory-Bank-Settings#settings) below.

### 5. Settings Page

Allows you to modify the settings within the selected category. For more information on each category, see [Settings](Memory-Bank-Settings#settings) below.

### 6. Load

If the memory bank you are editing isn't the one currently loaded, and you are in game, this button will load the memory bank.

### 7. Save

Saves the changed settings of the given memory bank and returns to the previous screen.

### 8. Make Default

Allows you to specify this memory bank to be loaded on the current connection (world, IP, realm) instead of the automatic one.

### 9. Delete

Deletes the given memory bank, and returns to the previous screen. **This is irreversible**.

### 10. Edit Memory Keys

Allows you to delete, reorder, and change the icon of this memory bank's memory keys.

![image](https://github.com/JackFred2/ChestTracker/assets/8350692/5ab31800-4065-46da-ac45-b2f7c220cce2)

#### 1. Reorder Handle

Click and drag to reorder the keys shown on the left of the main GUI. Disables automatic ordering.

#### 2. Icon Change

Allows you to select a different icon to be shown for this key. Useful for keys from custom dimensions.

#### 3. Memory Key

Displays the given memory key. As of 2.2.2 this is not editable.

#### 4. Delete

Deletes the given memory key. **This is irreversible**.

#### 5. Default Ordering Toggle

By default, Chest Tracker uses a 'Canonical' ordering of memory keys (Ender Chest > Overworld > The Nether > The End). This can be disabled by manually reordering, or enabled again with this button.

#### 6. Return

Returns to the Memory Bank Settings screen. Changes to memory keys are saved with the memory bank settings.

# Settings

## Filtering

### Only Named

### Container Filter

### Auto-add Placed Blocks

### Ender Chest Support

## Integrity

### Preserve Named

### Lifetime Counting Method

### Maximum Memory Lifetime

### Block Break Removing

### Periodic Check

## Manage

### Deletion within / outside range

### Highlight All

## Search

### Item List Range

### Search Range