# cordster.lua

`Config.Cordster` controls the Cordster community and chat app.

| Option | Default | Description |
| --- | --- | --- |
| `Domain` | `'cordster.gg'` | Domain shown in the app. |
| `MaxServerName` | `48` | Maximum community name length. |
| `MaxChannelName` | `32` | Maximum channel name length. |
| `MaxChannelsPerServer` | `50` | Maximum channels in one community. |
| `AllowMemberChannelCreate` | `true` | Lets members create channels. |
| `MaxMessageLength` | `2000` | Maximum message length. |
| `DefaultCategories` | list | Channel categories. |
| `DefaultChannels` | list | Channels created with a new community. |
| `ReactionEmojis` | list | Available message reactions. |
| `ServerColors` | list | Colors available for communities. |
| `PublicServers` | list | Public communities available to everyone. |
| `InviteEmail` | table | Email sent with community invites. |

Channel types are `text`, `announcement` and `voice`.
