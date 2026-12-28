# commands

## Player commands

| Command | Description |
| --- | --- |
| `/tablet` | Opens or closes the tablet. Requires the `mtl_tablet` item. |

## Keybind

| Key | Description |
| --- | --- |
| **F9** | Opens or closes the tablet. |

Change the default key with `Config.TabletKey` in `shared/config.lua`. Players can rebind it in **Settings → Key Bindings → FiveM → Open Tablet**.

## Items

| Item | Description |
| --- | --- |
| `mtl_tablet` | Opens the tablet when used. |
| `tablet_charger` | Charges the tablet battery. |

## Admin commands

| Command | Description |
| --- | --- |
| `/testnewsphoto` | Creates a test story in the News app. Requires the `command.testnewsphoto` ace permission. |

```cfg
add_ace group.admin command.testnewsphoto allow
```

## Useful exports

### Server

```lua
exports['MTL-Advanced-Tablet']:PlayerHasTabletItem(source)
exports['MTL-Advanced-Tablet']:OpenTabletForPlayer(source)
```

### Client

```lua
exports['MTL-Advanced-Tablet']:IsTabletOpen()
exports['MTL-Advanced-Tablet']:MinimizeTablet()
exports['MTL-Advanced-Tablet']:RestoreTablet()
```
