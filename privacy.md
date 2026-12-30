# Nova privacy information

Updated 30 December 2026.

Nova runs on Wispbyte and uses Discord to provide its bot and dashboard. Which records concern you depends on the features you use and how your server is configured.

**What changed on 30 December.** This update describes the current host, automatic moderation of new and edited messages, representation rewards, appeals and the limits of privacy controls. For a private data request, use [Nova support](https://discord.gg/3NkDeT7YA).

## Automatic moderation and member rewards

**Messages.** Nova reads ordinary server messages for text commands and enabled features. When a server enables the word filter, Nova checks new messages and edits against its blocked phrases. A match can cause deletion and a staff alert identifying the member, channel, violation type and action. Repeated violations can trigger a timeout. Contact the server’s moderators to challenge a decision. Nova does not use Discord message content to train AI models.

**Presence and server tags.** When a server enables representation rewards, Nova checks visible custom status text for configured phrases. It can also check whether a member displays the server’s tag using Discord profile information. Either match can qualify a member for roles. Nova can remove roles it assigned when it confirms the member no longer qualifies. Missing or offline presence alone does not trigger removal.

Nova stores the member ID, qualification state, accumulated qualifying time and role IDs it assigned for that server. These reward records do not contain full custom status text. A leaderboard can show qualifying time. People with access to the configured log channel can see which member qualified, the kind of match and role changes. Removing a phrase or tag does not erase existing records.

**Privacy controls.** Open `/privacy home` for the Privacy Centre or `/privacy policy` for the policy. Use `/privacy data` or `/privacy export` for a limited view of your data. In the current server, `/privacy optout` stops future automatic text and voice XP and `/privacy optin` resumes it where enabled. After opting out, use `/privacy delete` for XP deletion instructions. XP preferences do not change representation rewards, moderation, ticket processing or server counters. There is no individual switch for message moderation.

**Representation controls (Presence Privacy V1).** Where the new controls are available, open a fresh `/privacy home` panel and choose **Opt out of representation**. This stops Nova’s vanity feature from checking your status and server tag in that server, hides you from new leaderboard results and queues removal of rewards Nova recorded granting. Discord may still deliver presence events to the bot. Role removal can take time or require staff assistance. Your prior total is saved unless you select **Delete history** and confirm after role cleanup. This removes your live representation record. Your member ID and opt-out preference remain so that checks stay off. Old Discord posts and backup copies are unaffected. **Resume representation** allows future checks and rewards again. Earlier versions without these buttons do not offer individual representation opt-out. Contact support if the controls are missing.

## Signing in and joining the community

**Dashboard sign-in.** Discord asks for `identify` and `guilds`. Nova reads your basic profile and server list to find servers where you are the owner, an administrator, or have Manage Server permission. Its in-memory session holds your Discord ID, display name or username, avatar reference, and the IDs, names and icons of those manageable servers. A cookie identifies the session for up to one hour. Signing out ends it early. After reading your profile and server list, Nova requests revocation of the Discord access token.

**Joining the Nova community.** The separate community-join screen asks for `identify` and `guilds.join`. If you approve, Nova reads your Discord identity and asks Discord to add you to the Nova community server. This is a separate authorization from opening the dashboard.

## Records used by server features

| Feature | What Nova uses and who can see the result |
| --- | --- |
| Server configuration and activity | Nova saves the server ID and settings such as channel IDs, role IDs and message templates. The dashboard shows member and channel counts, the number of non-bot messages Nova has counted since tracking began, and recent activity. The message counter stores totals by server and minute. |
| Moderation, security and logs | A warning records the member’s Discord ID, moderator ID, reason and time. Moderation and security features can also use message text, roles and channel information to respond to events. When logging is enabled, people with access to the configured log channel can see the events Nova posts there. |
| Ban appeals | When enabled, Nova may send a banned member an invitation by direct message. In the appeal server, Nova checks eligibility and uses server and member IDs to manage a restricted appeal channel. The applicant, designated staff and people with administrative access may see the discussion. Staff can review the appeal and act on the ban. |
| Tickets | Ticket records identify the opener, category, assigned staff and closure. Transcripts can contain messages, intake answers and attachment links. The archive can be a restricted Discord channel or private storage on the bot host. See [Support tickets and transcripts](https://iqlarp.github.io/nova-policies/tickets.html). |
| Leveling, partnerships and economy | Nova keeps per-server member records for XP, participation, partnership credit and virtual balances or items. A leaderboard can show names, avatars, ranks and XP to people who can view the channel. |
| Welcome messages, boosts and giveaways | Discord IDs associate members with announcements, custom booster roles, giveaway entries and winners. Cards may display a member’s name or avatar. Leaving a giveaway removes the current entry. Completed draws can retain winner IDs. |
| Posts and social profiles | An image or GIF sent as a Discord channel attachment is visible to people who can read that channel. Published posts can display the media. Social commands publish links to the requested public profile. For Roblox, Nova sends the supplied username to Roblox to resolve the account. Discord may generate a link preview. |

## Storage and access

Nova encrypts its primary database, supported private files, locally archived ticket transcripts and application-created offline backup archives using AES-256-GCM. Public dashboard snapshots use plain JSON for aggregate counts, service statistics and the command catalogue. These descriptions cover application storage. Hosting-provider snapshots and copies held by Discord are separate.

The bot host stores server records and any host-side transcript copies. Discord delivers messages, posts, attachments and channel archives. Who can read a Discord copy depends on the channel’s permissions. For the separate rules about temporary owner-chat history, saved facts and OpenAI, see [Owner chat and AI replies](https://iqlarp.github.io/nova-policies/ai-replies.html).

## Retention and deletion requests

Server settings, moderation records, representation records, ticket transcripts and backups can remain longer than 30 days. Nova checks local transcripts against the server’s configured review period. The scheduled review flags records for review without automatically deleting them. There is no automatic expiry for representation records or warnings in this build. Closing a ticket removes its original channel after archiving. Signing out clears your dashboard session. Server records, archived copies and Discord messages are separate from that session.

To ask for a copy, correction or deletion of a record involving you, contact Nova support and ask how to submit the details privately. Identify the affected server and feature if you can. Keep ticket text and other personal details out of public channels. For a ticket transcript, ask staff to check both the Discord archive and the bot-host archive.

[Nova support server](https://discord.gg/3NkDeT7YA)
