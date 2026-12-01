# Nitrosend

Nitrosend is an email marketing platform built for AI agents. The `nitrosend` MCP server in this extension connects to `https://api.nitrosend.com/mcp` over Streamable HTTP. The first tool call opens a browser OAuth sign-in; run `/mcp auth nitrosend` to sign in again or switch logins.

- Call `nitro_get_status` first when the account, brand or sending readiness is unknown, and re-read it after switching account or brand.
- Follow the live tool schemas and the server's own instructions. Use `nitro_search_docs` when a product behavior or setup step is unclear.
- Never send live without the user's explicit approval. Review content, sender and audience with `nitro_review_delivery`, send a test with `nitro_send_test_message`, then send only after the user confirms.
- A draft or a test is not a delivered campaign. Report delivery and results only from what Nitrosend returns.
- The `nitrosend-email` skill in `skills/` covers campaigns, flows, audiences, tests and readback.
