# Requirements

## Required

| Resource | Purpose |
| --- | --- |
| [ox_lib](https://github.com/overextended/ox_lib) | Shared library used by the tablet and MTL-Bridge |
| [oxmysql](https://github.com/overextended/oxmysql) | Database access |
| [PolyZone](https://github.com/mkafrin/PolyZone) | Required by MTL-Bridge |
| MTL-Bridge | Connects the tablet to your framework, inventory, banking and other scripts |
| MTL-Picture-Assets | Provides the app and vehicle pictures shown in the tablet |

## Framework

One of the following, configured in `MTL-Bridge/shared/config.lua`:

- QBCore
- ESX
- Qbox

## Optional

- **MTL job resources** such as Police, EMS, Firefighter, Bus, Trucking, Tow, Construction, Backup and URides. Their apps only work fully when the matching resource is running.
- **MTL-Advanced-Tax-System** for taxes in the Banking app.
- **Finnhub API key** if you want real market prices in the Stock Market app.
