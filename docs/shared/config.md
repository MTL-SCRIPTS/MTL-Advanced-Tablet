# config.lua

`shared/config.lua` holds the main tablet settings.

## General

| Option | Default | Description |
| --- | --- | --- |
| `Config.UseTabletNotifications` | `true` | Use the tablet's own notifications. Set to `false` to use your notification script. |
| `Config.Debug` | `true` | Prints debug messages. Turn off on a live server. |
| `Config.DebugLoadTiming` | `false` | Prints tablet load timings in F8. |
| `Config.DebugWallpapers` | `false` | Extra logs for wallpaper uploads and saving. |
| `Config.TabletKey` | `"F9"` | Default key to open the tablet. Players can rebind it in their FiveM key settings. |

## Config.Network

Controls Wi-Fi and cellular data.

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Turns the network system on or off. |
| `JobAppsRequireNetwork` | `true` | Job apps need Wi-Fi or cellular data. |
| `CellularExtraDrainPerMin` | `1.8` | Extra battery drain while using cellular data. |
| `DefaultWifiPlan` | `'free'` | Data plan new players start with. |
| `JobAppIds` | list | Job apps that need a connection. |
| `OnlineAppIds` | list | Other apps that need a connection. |

### WifiPlans

Each plan has an `id`, `label`, `description`, `dataMB`, `price`, `account` and `leaseTier`. Use `dataMB = -1` for unlimited data.

| Plan | Data | Price |
| --- | --- | --- |
| Free | 512 MB | $0 |
| Lite | 2 GB | $75 |
| Standard | 5 GB | $150 |
| Pro Data | 15 GB | $275 |
| Unlimited | No cap | $350 |

### Networks

Public networks can be found anywhere. Secured networks can be limited to jobs and a location.

```lua
lspd_staff = {
    id = 'lspd_staff',
    label = 'LSPD Staff',
    secured = true,
    jobs = { 'police' },
    coords = vector3(441.2, -981.9, 30.7),
    range = 120.0,
},
```

## Config.EnableApps

Turn job apps on or off. Disable any app whose resource you do not run.

```lua
Config.EnableApps = {
    police = true,
    construction = true,
    ambulance = true,
    firefighter = true,
    bus = true,
    banktruck = true,
    backup = true,
}
```

## Config.PoliceJail

Jailing from the Police app's person lookup, sent through MTL-Bridge.

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Enables jailing from the tablet. |
| `maxSentenceMinutes` | `9999` | Longest sentence allowed. |
| `maxDistance` | `50.0` | How close the target must be. `0` disables the check. |
| `collectFine` | `true` | Collects the fine when jailing. |
| `requireOnline` | `true` | The target must be online. |
| `seizeEvidence` | `true` | Moves selected items into evidence lockers. |
| `createArrestReportPrompt` | `true` | Offers to file a report after jailing. |
| `seizeBlocklist` | list | Items that can never be seized. |

## Config.URidesApp

| Option | Default | Description |
| --- | --- | --- |
| `MaxActiveRides` | `3` | Maximum active rides. |
| `MaxActiveDeliveries` | `2` | Maximum active food deliveries. |
| `ShowNotifications` | `true` | Shows notifications for new orders. |
| `AutoAcceptOrders` | `false` | Accepts orders automatically when available. |
| `SoundEnabled` | `true` | Plays URides sounds. |
| `DefaultPathType` | `"shortest"` | `"shortest"`, `"fastest"` or `"balanced"`. |
| `OrderRefreshDelay` | `5` | Seconds before the order list refreshes. |
| `GPSVoiceEnabled` | `true` | Enables GPS voice navigation. |
| `Sounds` | table | Volume and sound files for rides, deliveries and messages. |

## Config.Carrier

The carrier app where players lease storage and buy data plans.

- `name`, `tagline`, `supportLine`: branding shown in the app.
- `StorageLease`: minimum and maximum storage, slider step and pricing tiers.
- `LeasePresets`: one-tap storage shortcuts.
- `LeaseAddons`: stackable storage and service add-ons.
- `LeaseBundles`: packages that combine storage and a data plan.

## Config.TabletStorage

| Option | Default | Description |
| --- | --- | --- |
| `baseStorageMB` | `128` | Starting storage. |
| `reservedMB` | `48` | Storage reserved by the system. |
| `defaultAppMB` | `14` | Size used for apps not listed in `AppSizes`. |
| `downloadMsPerMB` | `90` | Download time per MB. |
| `minDownloadMs` / `maxDownloadMs` | `1800` / `9000` | Download time limits. |
| `freeHomePages` | `3` | Home screen pages that cost no storage. |
| `homePageMB` | `16` | Storage used by each extra home page. |
| `maxHomePages` | `8` | Maximum home screen pages. |
| `UpgradeTiers` | list | Storage upgrades players can buy. |
| `AppSizes` | table | Storage size of each app in MB. |

## Config.Games

Lists the games inside the Games hub: Solitaire, FreeCell and Caroute.

## Config.Music

`Genres` sets the genre cards in the Music app. Each card has a `name`, `image`, `icon` and `searchQuery`.

## Config.StockMarket

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Enables the stock market. |
| `DataSource` | `'simulated'` | `'simulated'` for generated prices or `'finnhub'` for real quotes. |
| `PaymentAccount` | `'bank'` | Account used for trades. |
| `TradingFee` | `0.0015` | Fee on each trade. |
| `MinOrderAmount` / `MaxOrderAmount` | `10` / `500000` | Order limits. |
| `TickIntervalMs` | `5000` | How often prices update. |
| `HistoryPoints` | `72` | Number of points kept for charts. |
| `Finnhub` | table | API key and refresh settings for real quotes. |
| `Assets` | table | Stocks, crypto and forex available to trade. |
| `News` | list | Market news headlines. |

## Config.Playtube

`MaxResults` limits search results, `ShortsQuery` sets the shorts search, `Account` controls account confirmation emails and `Categories` sets the browse categories.

## Language

| Option | Default | Description |
| --- | --- | --- |
| `Config.DefaultLocale` | `"en"` | Language used until a player picks one. |
| `Config.TabletLanguages` | list | Languages offered during first-time setup. |

Only list languages that exist in both `locales/` and `html/locales/`.

## Config.LockscreenNotifications

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Shows notifications on the lock screen. |
| `MaxVisible` | `3` | Maximum notifications shown at once. |
| `ClearOnUnlock` | `false` | Clears notifications when the tablet is unlocked. |
| `DefaultDuration` | `0` | Time in ms before a notification disappears. `0` keeps it until closed. |

## Config.Email

Controls the Email app name, folders, first-time account setup and the welcome email.

## Config.TransitGo

Settings for the Transit app.

- `BrandName`: name shown in the app.
- `MapImageUrl`, `MapWorld` and zoom options: the transit map.
- `RouteCancel`: Discord webhook per job when a driver cancels a route.
- `Management`: who can see the Management tab and when violation reports are sent.
- `RouteViolations`: Discord webhook per job for violation reports.

The keys in `RouteCancel` and `RouteViolations` must match your framework job names.

```lua
RouteCancel = {
    bus = {
        Webhook = 'YOUR_DISCORD_WEBHOOK',
        MinReasonLength = 10,
        MaxReasonLength = 500,
    },
},
```

## Config.Banking

| Option | Default | Description |
| --- | --- | --- |
| `BrandName`, `ProductName`, `Tagline` | text | Branding shown in the Banking app. |
| `UseOkokTransactions` | `true` | Uses okokBanking transactions when available. |
| `Taxes` | table | Links to `MTL-Advanced-Tax-System`. |
| `EmailDomain` | text | Domain used for banking emails. |
| `SavingsAnnualRate` | `1.9` | Yearly savings interest. |
| `DefaultSavingsGoal` | `10000` | Starting savings goal. |
| `SecurityPinMinLength` / `SecurityPinMaxLength` | `4` / `6` | PIN length limits. |
| `BillPayees` | list | Companies players can pay bills to. |
| `EmailNotifications` | table | Emails sent for banking activity. |

Your banking script is selected in `MTL-Bridge/shared/config.lua` with `Config.BankingScript`.

### Loans

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Enables loans. |
| `MinAmount` / `MaxAmount` | `1000` / `50000` | Loan limits. |
| `DefaultAPR` | `12.0` | Interest rate. |
| `TermWeeks` | `12` | Loan length in weeks. |
| `LateFee` | `250` | Fee for a missed payment. |
| `MaxActiveLoans` | `1` | Loans a player can have at once. |
| `MinMonthlyIncome` | `1200` | Minimum income to qualify. |
| `MinApprovalScore` | `55` | Minimum approval score. |
| `DenyUnemployedAbove` | `8000` | Largest loan for unemployed players. |
| `PaymentIntervalHours` | `168` | Hours between payments. |
