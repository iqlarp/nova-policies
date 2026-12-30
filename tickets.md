# Support tickets and transcripts

Updated 30 December 2026.

When you open a ticket, Nova creates a Discord channel for you and the support team. If the server uses an intake form, your submitted answers are posted in that ticket and can appear in its transcript.

## What the transcript contains

On closure, Nova reads the messages it can retrieve, orders them by time and creates a text transcript. It records the server and channel names and IDs, the time of export, and each available message’s timestamp, author tag and Discord ID, text and attachment links. For embeds, Nova includes their titles and descriptions, which can contain intake answers or link-preview text.

## Where the transcript goes

| Archive configuration | What happens when a ticket closes |
| --- | --- |
| A restricted text channel passes Nova’s archive-permission check | Nova posts the transcript there. People with access to that channel can read it. |
| The selected text channel is visible more widely | Nova uses a separately configured restricted archive if one passes the check. Otherwise it saves the transcript encrypted on the bot host. The wider channel can receive a closure notice without the conversation attached. |
| The configured destination is missing, invalid or the ticket channel itself | Nova leaves the ticket open and reports the configuration problem. |

The private Discord archive post identifies the opener, closer, category, review decision and assigned staff, when applicable. After archiving, Nova deletes the original ticket channel and records the closure time and closer’s Discord ID. The archive survives deletion of the original channel.

If a ticket channel is already gone, Nova can mark its record closed without recreating the missing conversation. Existing archives are separate. Local transcript reviews do not automatically erase archived copies. For a deletion request, identify the server and ticket privately so staff can check both archive locations.

For a private request about your ticket data, use [Privacy and data requests](https://iqlarp.github.io/nova-policies/privacy.html#retention-and-deletion-requests).
