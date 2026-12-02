## AI replies

When Nova requests an AI reply, it sends the request input and Nova’s
reply instructions to OpenAI. It also sends a safety identifier created
by hashing the requesting user’s Discord ID. This identifier is consistent
across requests from the same Discord account. Nova sets `store: false`
on the reply request.
## AI chat and conversation history

Only the bot owner can use Nova’s AI chat. Nova takes the text the owner
enters after a chat command or, in a server, after a mention of Nova at
the start of a message.

Nova generates a simulated reply locally and adds the owner’s input and
Nova’s reply to its conversation history. Direct messages have a separate
history from server conversations. In servers, Nova keeps a separate
history for each channel.

This chat feature does not send prompts, conversation history, or replies
to OpenAI. It does not add other members’ messages to the chat history.

Nova keeps temporary chat history in the running bot’s memory. For each
conversation, it keeps up to 20 entries. The owner’s prompt and Nova’s
reply each count as one entry. Each entry includes the text, who sent it
(owner or bot), and a timestamp. When a conversation exceeds 20 entries,
Nova drops its oldest entry.

Nova keeps up to 50 conversation histories. When it adds a 51st, it
removes the earliest-created history. The bot owner can clear a history,
and restarting the bot clears all of these temporary histories.Nova keeps temporary chat history in the running bot’s memory. For each
conversation, it keeps up to 20 entries. The owner’s prompt and Nova’s
reply each count as one entry. Each entry includes the text, who sent it
(owner or bot), and a timestamp. When a conversation exceeds 20 entries,
Nova drops its oldest entry.

Nova keeps up to 50 conversation histories. When it adds a 51st, it
removes the earliest-created history. The bot owner can clear a history,
and restarting the bot clears all of these temporary histories.
