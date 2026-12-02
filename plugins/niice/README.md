# Niice

Niice is a brand portal. It keeps the guidelines, tone of voice, visual
identity, products, campaigns and assets of a brand in one place. This plugin
connects Claude to the Niice portal of your brand.

## Install

In Claude Code:

```
/plugin install niice --marketplace niice/ai-plugins
```

In the Claude app, install "Niice" from Customize > Plugins.

## What the plugin does

The plugin has two parts:

- **The Niice connector**, a remote MCP server at `https://niice.co/mcp`. It
  gives Claude tools to read and edit your brand portal.
- **Two skills** that tell Claude when to use the connector:
  - `niice-brand-lookup`: before brand or creative work (copy, designs,
    imagery, naming, colors, typography), Claude reads the guidelines in your
    portal and uses them as the source of truth.
  - `niice-review-submit`: when Claude makes or exports an image, a video or
    a design, it offers to send the asset to the review feed of your brand.
    It shows a card with a "Send for review" button. For a file that Claude
    holds and cannot pass to the card, Claude asks you one short question
    instead. Nothing goes to Niice until you click "Send for review" or tell
    Claude to send it. If you tick "Also send later images and designs from
    this chat" on the card, Claude sends the later assets of that chat with
    no card, and tells you in one line. A new chat asks again.

The plugin runs no code on your computer. It has no hooks, no commands and
no local server.

## Sign-in

When you connect the connector, you sign in with your Niice account. The
connector then acts as you, with the access that your Niice account has.
You need a Niice account to use the plugin.

## Data that the plugin sends

All data goes to Niice (`niice.co`) only, through the connector. The plugin
sends no data to other services.

- **Tool calls.** When Claude uses a Niice tool, the connector gets the tool
  arguments: for example a search text, the content of a page that Claude
  writes, or the id of an entry.
- **Files.** Claude sends a file to Niice only when you ask for it, when you
  say yes to its question, or when you click "Send for review" on a card.
  After you tick "Also send later images and designs from this chat" on a
  card, Claude also sends the later finished assets of that chat, until the
  chat ends. A file can go as its bytes, or as a public URL that the Niice
  server then downloads.
- **Sign-in token.** Your client keeps the token from the sign-in and sends
  it with each call.

Niice stores this data in your Niice account. The
[Niice privacy policy](https://niice.com/legal/privacy) tells how Niice
keeps and uses it.

## Support

Write to the Niice team from https://niice.com.
