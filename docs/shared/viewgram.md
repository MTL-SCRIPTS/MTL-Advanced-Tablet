# viewgram.lua

`Config.Viewgram` controls the Viewgram photo feed.

| Option | Description |
| --- | --- |
| `NPCs` | Computer-controlled accounts that post on the feed. |
| `PostTemplates` | Post text for each NPC personality. |
| `Locations`, `Cars`, `Foods`, `Exercises`, `MusicGenres` | Words filled into post templates. |
| `PhotoUrls` | Images used for NPC posts. |
| `DefaultFollows` | Accounts new players follow automatically. |

## Stories

| Option | Default | Description |
| --- | --- | --- |
| `LifetimeSeconds` | `86400` | How long a story lasts. |
| `SlideDurationMs` | `5000` | Time each story slide is shown. |
| `MaxCaptionLength` | `200` | Maximum caption length. |
| `StoryTemplates` | list | Captions for NPC stories. |

## PostGeneration

| Option | Default | Description |
| --- | --- | --- |
| `InitialPostsPerNPC` | `{1, 3}` | Posts each NPC creates on server start. |
| `PeriodicPostCount` | `{1, 3}` | Posts created each interval. |
| `ImageChance` | `0.4` | Chance a post has an image. |
| `CommentChance` | `0.7` | Chance a post has comments. |
| `MaxCommentsPerPost` | `5` | Maximum comments per post. |
| `PostHistoryLimit` | `100` | Posts kept in memory. |
| `GenerationInterval` | `300000` | Time in ms between new posts. |
