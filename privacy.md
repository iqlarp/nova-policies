# Nova privacy information

Updated 5 December 2026.

Nova runs on Fade and uses Discord to provide its bot and dashboard. Which records concern you depends on the features you use and how your server is configured.

## Signing in and joining the community

**Dashboard sign-in.** Discord asks for `identify` and `guilds`. Nova reads your basic profile and server list to find servers where you are the owner, an administrator, or have Manage Server permission. Its in-memory session holds your Discord ID, display name or username, avatar reference, and the IDs, names and icons of those manageable servers. A cookie identifies the session for up to one hour. Signing out ends it early. After reading your profile and server list, Nova requests revocation of the Discord access token.

**Joining the Nova community.** The separate community-join screen asks for `identify` and `guilds.join`. If you approve, Nova reads your Discord identity and asks Discord to add you to the Nova community server. This is a separate authorization from opening the dashboard.

## Records used by server features

| Feature | What Nova uses and who can see the result |
| --- | --- |
| Server configuration and activity | Nova saves the server ID and settings such as channel IDs, role IDs and message templates. The dashboard shows member and channel counts, the number of non-bot messages Nova has counted since tracking began, and recent activity. The message counter stores totals by server and minute. |
| Moderation, security and logs | A warning records the member’s Discord ID, moderator ID, reason and time. Moderation and security features can also use message text, roles and channel information to respond to events. When logging is enabled, people with access to the configured log channel can see the events Nova posts there. |
| Tickets | Ticket records identify the opener, category, assigned staff and closure. Transcripts can contain messages, intake answers and attachment links. The archive can be a restricted Discord channel or private storage on the bot host. See [Support tickets and transcripts](https://iqlarp.github.io/nova-policies/tickets.html). |
| Leveling, partnerships and economy | Nova keeps per-server member records for XP, participation, partnership credit and virtual balances or items. A leaderboard can show names, avatars, ranks and XP to people who can view the channel. |
| Welcome messages, boosts and giveaways | Discord IDs associate members with announcements, custom booster roles, giveaway entries and winners. Cards may display a member’s name or avatar. Leaving a giveaway removes the current entry. Completed draws can retain winner IDs. |
| Posts and social profiles | An image or GIF sent as a Discord channel attachment is visible to people who can read that channel. Published posts can display the media. Social commands publish links to the requested public profile. For Roblox, Nova sends the supplied username to Roblox to resolve the account. Discord may generate a link preview. |
| Music | For attachment playback, Nova retrieves audio from Discord, creates a temporary file on the bot host and reads track metadata such as title, artist and duration. The player uses the member’s voice-channel membership for access and shows track information to listeners. This playback flow uses Discord attachments and does not request a Spotify login. |

The bot host stores server records and any host-side transcript copies. Discord delivers messages, posts, attachments and channel archives. Who can read a Discord copy depends on the channel’s permissions. For the separate rules about temporary owner-chat history, saved facts and OpenAI, see [Owner chat and AI replies](https://iqlarp.github.io/nova-policies/ai-replies.html).

## Retention and deletion requests

Nova has no scheduled expiry for ticket transcripts or moderation warnings in this build. Closing a ticket removes its original channel after archiving. Signing out clears your dashboard session. Server records, archived copies and Discord messages are separate from that session.

To ask for a copy, correction or deletion of a record involving you, contact Nova support and ask how to submit the details privately. Identify the affected server and feature if you can. Keep ticket text and other personal details out of public channels. For a ticket transcript, ask staff to check both the Discord archive and the bot-host archive.

[Nova support server](https://discord.gg/xX8MmCqJs6)
