# darkweb.lua

`Config.DarkWeb` controls the Dark Web marketplace.

| Option | Default | Description |
| --- | --- | --- |
| `PaymentAccount` | `'cash'` | `'cash'`, `'bank'` or `'crypto'`. |
| `MinPoliceOnline` | `0` | Police needed online to access the app. `0` means always available. |
| `PurchaseCooldown` | `5` | Seconds between purchases. |
| `Categories` | list | Marketplace categories. |
| `Listings` | list | Items and services for sale. |

## Listing example

```lua
{
    id = 'dw_lockpick_set',
    category = 'tools',
    title = 'Advanced Lockpick Set',
    description = 'Professional bypass kit. Wear gloves.',
    seller = 'RustKey',
    price = 1200,
    item = 'advancedlockpick',
    amount = 1,
    stock = 40,
    risk = 'low',
},
```

Make sure every `item` exists in your inventory. For a service that gives no item, set `item = nil`, `amount = 0` and `service = true`.
