# Ultron OAuth client

This repository only hosts Ultron's OAuth Client ID Metadata Document, as described in the
[MCP authorization spec (2025-11-25)](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization):

https://reileymeeks.github.io/ultron-client/ultron-client.json

Ultron is a local assistant that runs on its owner's Mac. When it signs in to an MCP server whose
authorization server accepts metadata documents, it uses that address as its client ID. The
document describes a public client whose only redirect addresses are its own callback on the
same Mac (`127.0.0.1` / `localhost`, port 8420), so no token can be sent anywhere else.
It contains no secrets.
