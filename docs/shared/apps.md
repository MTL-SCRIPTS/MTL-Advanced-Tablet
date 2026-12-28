# apps.lua

`shared/apps.lua` defines every app on the tablet.

## Config.Apps

Apps that come pre-installed for every player: Settings, Carrier, App Store, News, Calculator, Email, Banking, Calendar and Games.

## Config.AppStore

| Option | Default | Description |
| --- | --- | --- |
| `JobLockMode` | `'locked'` | `'locked'` shows job apps with a lock badge. `'hidden'` hides them unless already installed. |
| `JobLockDeniedMessage` | text | Message shown when a player lacks the required job. |
| `CustomCategories` | table | Lets players create their own app categories. |
| `CategoryLabels` | table | Display names for app categories. |
| `AvailableApps` | table | Apps players can download. |

## App fields

| Field | Description |
| --- | --- |
| `id` | Internal app id. Do not change it. |
| `name` | Name shown on the tablet. |
| `description` | Short description. |
| `icon` | Font Awesome icon. |
| `background` | App image. |
| `backgroundColor` | Fallback background color or gradient. |
| `textColor` | Text color. |
| `allowedjobs` | Jobs that can use the app. Leave `{}` to allow everyone. |
| `is_default` | `true` for pre-installed apps. |
| `developer`, `version`, `category` | Details shown in the App Store. |
| `screenshots`, `features` | Content for the App Store details page. |

### Changing job access

```lua
["police"] = {
    id = "police",
    name = "Police Portal",
    allowedjobs = { "police", "sheriff" },
    -- ...
},
```

## Available App Store apps

| id | App | Description |
| --- | --- | --- |
| `police` | Police Portal | Law enforcement tools |
| `backup` | Backup CAD | Request ground and air backup |
| `boosting` | BoostNet | Boosting contracts |
| `banktruck` | VaultLink | Cash truck pings |
| `atm` | ATM Network | Prepare ATM breaches |
| `zipties` | Shadow Ledger | Zip tie robbery rank and XP |
| `drifting` | MTL Drift | Drift rank, leaderboards and challenges |
| `pets` | My Pets | Pet status and GPS tracker |
| `drugs` | Narcotics | Drug sales and progression |
| `firefighter` | Fire Department | Emergency response and reports |
| `ems` | EMS Portal | Medical response services |
| `towtruck` | Tow Truck Services | Roadside and fleet assistance |
| `construction` | BuildPro | Construction contracts |
| `transit` | Transit Live | Bus and train map, passes and driver CAD |
| `music` | Music Player | Music playback |
| `stockmarket` | LS Markets | Stocks, crypto and forex trading |
| `playtube` | PlayTube | Video streaming |
| `game_solitaire` | Solitaire | Card game |
| `game_freecell` | FreeCell | Card game |
| `game_caroute` | Caroute | Card game |
| `urides` | URides | Ride hailing and food delivery |
| `trucker` | Trucker | Haul contracts and career progress |
| `mechanic` | Mechanic | Shops, bills and service history |
| `dealership` | Dealership | Create and manage dealerships |
| `hitman` | Hitman | Hit contracts |
| `lookook` | Lookook | Social network |
| `cordster` | Cordster | Communities and voice rooms |
| `x` | Xocial | Microblog and trends |
| `viewgram` | Viewgram | Photo sharing |
| `darkweb` | Dark Web | Underground marketplace |
| `mafia` | Family Office | Compound and crew management |
| `business` | Business | Classified ads |

## Config.Home

`DefaultDockApps` sets the apps pinned to the dock by default.
