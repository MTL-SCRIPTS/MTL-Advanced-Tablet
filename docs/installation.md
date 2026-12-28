# Installation

## 1. Add the resource

Place the `MTL-Advanced-Tablet` folder in your server's `resources` folder. Keep the folder name unchanged.

## 2. Import the database

Run the `main.sql` file for your framework:

| Framework | File |
| --- | --- |
| QBCore | `sql/QBCore/main.sql` |
| ESX | `sql/ESX/main.sql` |
| Qbox | `sql/Qbox/main.sql` |

Each folder also contains:

- `alter.sql` adds newer tables to an existing tablet database without removing data.
- `refresh.sql` deletes all tablet tables. Only use it when you want a completely clean install.

## 3. Add the items

The tablet needs two items: `mtl_tablet` and `tablet_charger`.

### ox_inventory

Paste this into `ox_inventory/data/items.lua`:

```lua
['mtl_tablet'] = {
    label = 'Tablet',
    weight = 500,
    stack = false,
    close = true,
    consume = 0,
    description = 'MTL service tablet',
    client = {
        event = 'MTL-Advanced-Tablet:client:open',
    },
},

['tablet_charger'] = {
    label = 'Tablet Charger',
    weight = 200,
    stack = true,
    close = true,
    consume = 0,
    description = 'USB charger for the MTL tablet',
    client = {
        event = 'MTL-Advanced-Tablet:client:useTabletCharger',
    },
},
```

Copy the images from `install/images/` into `ox_inventory/web/images/`.

### QBCore or Qbox shared items

Paste this into your framework's `shared/items.lua`:

```lua
mtl_tablet = {
    name = 'mtl_tablet',
    label = 'Tablet',
    weight = 500,
    type = 'item',
    image = 'mtl_tablet.png',
    unique = true,
    useable = true,
    shouldClose = true,
    description = 'MTL service tablet',
},

tablet_charger = {
    name = 'tablet_charger',
    label = 'Tablet Charger',
    weight = 200,
    type = 'item',
    image = 'tablet_charger.png',
    unique = false,
    useable = true,
    shouldClose = true,
    description = 'USB charger for the MTL tablet',
},
```

Copy the images from `install/images/` into your inventory's image folder.

### ESX

Add both items to your `items` table:

```sql
INSERT INTO `items` (`name`, `label`, `weight`) VALUES
    ('mtl_tablet', 'Tablet', 1),
    ('tablet_charger', 'Tablet Charger', 1);
```

## 4. Start the resources

Add this to your `server.cfg` after your framework:

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure MTL-Bridge
ensure MTL-Picture-Assets
ensure MTL-Advanced-Tablet
```

Start your MTL job resources after the tablet.

## 5. Configure

1. Open `shared/config.lua` and turn off any apps in `Config.EnableApps` that your server does not use.
2. Open `shared/apps.lua` and set `allowedjobs` on each job app to match your server's job names.
3. Update `Config.Network.Networks` with your own job names and locations.
4. Set `Config.Debug = false` once everything works.

## 6. Test

Give yourself an `mtl_tablet` item and press **F9** or type `/tablet`.
