# x.lua

`Config.Xocial` controls the Xocial microblog.

| Option | Default | Description |
| --- | --- | --- |
| `Domain` | `'xocial.ls'` | Domain shown in the app. |
| `MaxPostLength` | `280` | Maximum post length. |
| `MaxBioLength` | `160` | Maximum profile bio length. |
| `DefaultBanner` | URL | Default profile banner. |
| `TrendingTags` | list | Tags shown in the trending section. |
| `PostTemplates` | list | NPC post text. `%s` is replaced by a location. |
| `Locations` | list | Locations used in NPC posts. |
| `PhotoUrls` | list | Images for NPC posts. |
| `DefaultFollows` | list | Accounts new players follow automatically. |
| `NPCs` | list | Computer-controlled accounts. Set `verified = true` for a verified badge. |

## PostGeneration

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Lets NPCs create posts. |
| `IntervalMs` | `360000` | Time in ms between new posts. |
| `MaxNpcPostsPerTick` | `3` | Maximum posts per interval. |
| `ImageChance` | `0.2` | Chance a post has an image. |
