# Owner chat and AI replies

Updated 5 December 2026.

## Temporary chat history

Only the bot owner can use this chat. A chat command works in a direct message or server channel. In a server, the owner can also start a message by mentioning Nova. The current cloud build generates a simulated reply on the bot host. This command does not send the conversation to OpenAI.

Nova keeps one history for direct messages and a separate history for each server channel where the owner chats. Each history holds up to 20 entries. A prompt and its reply count as two entries. Each contains the text, role and time. Only the owner’s prompts and Nova’s replies enter these histories.

When a history fills, Nova drops the oldest entry. When a new conversation would exceed 50 histories, it drops the earliest-created history. The owner can clear the direct-message history. Restarting Nova clears all in-memory histories. Messages already posted in Discord remain subject to Discord’s message and channel controls.

## Facts the owner chooses to save

In direct messages, the owner can explicitly save, update or forget a project fact. Nova stores up to 200 entries on the bot host, with a key, value and update time. These entries survive a restart and can be removed by the owner separately from clearing chat history.

## Separate OpenAI integration

The cloud source includes an OpenAI integration that the current chat command does not call. If used, it sends the owner’s input to OpenAI for moderation. For an allowed request, it sends the input, Nova’s reply instructions and a stable safety identifier derived by hashing the owner’s Discord ID to generate a reply. It also checks the generated reply with OpenAI moderation. The reply request sets `store: false`.

[OpenAI API data controls](https://platform.openai.com/docs/guides/your-data) · [Nova privacy and data requests](https://iqlarp.github.io/nova-policies/privacy.html)
