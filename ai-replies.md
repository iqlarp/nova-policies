## AI replies

When Nova requests an AI reply, it sends the request input and Nova’s
reply instructions to OpenAI. It also sends a safety identifier created
by hashing the requesting user’s Discord ID. This identifier is consistent
across requests from the same Discord account. Nova sets `store: false`
on the reply request.
