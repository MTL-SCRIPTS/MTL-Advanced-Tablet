# lookook.lua

`Config.Lookook` controls the Lookook social network.

| Option | Default | Description |
| --- | --- | --- |
| `Domain` | `'lookook.lu'` | Domain shown in the app. |
| `MaxPostLength` | `500` | Maximum post length. |
| `MaxBioLength` | `200` | Maximum profile bio length. |
| `DefaultCover` | URL | Default profile cover image. |
| `Reactions` | list | Available reactions. |
| `Locations` | list | Locations used in NPC posts. |
| `PostTemplates` | list | NPC post text. `%s` is replaced by a location. |
| `PhotoUrls` | list | Images for NPC posts. |
| `DefaultConnects` | list | Accounts new players are connected with. |
| `NPCs` | list | Computer-controlled profiles. |

## PostGeneration

| Option | Default | Description |
| --- | --- | --- |
| `Enabled` | `true` | Lets NPCs create posts. |
| `IntervalMs` | `420000` | Time in ms between new posts. |
| `MaxNpcPostsPerTick` | `2` | Maximum posts per interval. |
| `ImageChance` | `0.35` | Chance a post has an image. |
