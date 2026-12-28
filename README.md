# MTL-Advanced-Tablet

In-game service tablet for MTL Scripts with job apps, an App Store, banking, social apps, carrier data plans and more.

**Version:** 1.2.3 (see `fxmanifest.lua`)
**Depends on:** `MTL-Bridge` (must start first)
**Frameworks:** QBCore, ESX and Qbox through MTL-Bridge

## What it does

- Opens with the `mtl_tablet` item, the **F9** keybind or `/tablet`
- Job apps for Police, EMS, Firefighter, Transit, Trucker, Tow, Construction, Backup, Mechanic, URides and more
- Lifestyle apps including Banking, Email, News, Music, PlayTube, Stock Market, social feeds, Dark Web, Business and Games
- App Store where players download and manage their apps
- Carrier app with data plans and tablet storage leases
- Battery system that recharges with the `tablet_charger` item or inside a vehicle
- Network system where job and online apps need Wi-Fi or cellular data
- 27 languages that each player can choose during setup

## Start order

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure MTL-Bridge
ensure MTL-Picture-Assets
ensure MTL-Advanced-Tablet
# then your MTL job resources
```

## Documentation

- [Requirements](docs/requirements.md)
- [Installation](docs/installation.md)
- [shared](docs/shared/README.md)
- [commands](docs/commands.md)

## Support

Need help? Join the [MTL Scripts Discord](https://discord.gg/BDFhe54dpg).
