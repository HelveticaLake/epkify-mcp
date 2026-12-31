# EPKify for MCP

EPKify connects an AI assistant to your EPKify account so you can prepare and update electronic press kits for musicians and other creative professionals. Review your kit in EPKify Studio before sharing it.

## Connect in VS Code

1. Open the Command Palette and run **MCP: Add Server**.
2. Choose **HTTP** and enter `https://epkify.com/api/mcp/mcp`.
3. Name it **EPKify** and follow the sign-in prompt when you start or use the server. Approve the connection with the EPKify account you want to use.

This is a hosted Streamable HTTP server. This repository contains documentation and a Claude plugin manifest; you can connect to the server directly without installing anything.

## Tools that publish, delete, or change access

None of the EPKify MCP tools sends messages or makes payments. Before each consequential action, the assistant asks the user to confirm the specific press kit and action, and proceeds only after the user agrees:

- `publish_epk`: Makes the selected press kit public so anyone can view it at its EPKify web address. The assistant asks for the user's confirmation before doing this.
- `delete_epk`: Permanently deletes the selected press kit and removes its public page if it was published. This cannot be undone. The call also requires `confirm: true`. The assistant asks for the user's confirmation before doing this.
- `create_epk`: Creates a press kit, which is private by default. Setting its visibility to public publishes it immediately. It can also create a password-protected or unlisted kit. The assistant asks for the user's confirmation before creating a kit that is public, unlisted, or password-protected.
- `update_epk`: Overwrites or clears saved content, which cannot be restored. It can publish or unpublish a kit, change who can view it, and add or remove password protection. The assistant asks for the user's confirmation before doing this.
- `save_epk_basics`: Saves the artist name, description of their sound, city, and booking email. It overwrites the existing name and booking email when new values are supplied, and changes to a published kit can appear on its public page. The assistant asks for the user's confirmation before doing this.
- `update_epk_photos`: Changes the cover photo or permanently deletes selected photos from the kit and from storage. Deleted photos cannot be restored. The assistant asks for the user's confirmation before doing this.

These confirmations are instructions to the assistant. The MCP server itself does not prompt the user; the chat app may also ask for approval depending on its settings.

## Try it

- “Show me my EPKify press kit.”
- “Suggest a shorter bio for my press kit. Show me the draft before applying it.”

[Setup guide](https://epkify.com/connect) · [API documentation](https://epkify.com/api/docs) · [Privacy policy](https://epkify.com/privacy)
