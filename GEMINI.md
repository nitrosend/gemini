# Nitrosend

Nitrosend is an email marketing platform built for AI agents. The `nitrosend` MCP server in this extension connects to `https://api.nitrosend.com/mcp` over Streamable HTTP. Sign-in is browser OAuth. If the Nitrosend tools are missing or fail authentication, or the user wants a different login, ask the user to run `/mcp auth nitrosend`; you cannot run that command yourself.

- Call `nitro_get_status` first when the account, brand or sending readiness is unknown, and re-read it after switching account or brand.
- Follow the live tool schemas and the server's own instructions. Use `nitro_search_docs` when a product behavior or setup step is unclear.
- Never send a campaign live or activate a flow without the user's explicit approval. Review content, sender and audience with `nitro_review_delivery`, offer a test with `nitro_send_test_message` to an address the user gives you, then go live only after the user confirms.
- A draft or a test is not a delivered campaign. Report delivery and results only from what Nitrosend returns.
- The bundled `nitrosend-email` skill covers campaigns, flows, audiences, tests and readback.
