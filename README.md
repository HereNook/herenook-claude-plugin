# HereNook plugin

Set up and look after [HereNook](https://herenook.com) Nooks from a chat, without a browser. A Nook is a business's own little web app, made of blocks called Nooklets: bookings, a guided chat, a menu, reviews, a social feed and more.

Tell Claude about a business. It interviews you, researches the business on the web, shows you what it found (what's confirmed, what's new, what contradicts), and builds the Nook once you agree the plan. It previews the page in the chat, and publishes only when you say yes.

Full documentation: [herenook.com/ai](https://herenook.com/ai)

## What's inside

- **One connection to HereNook** (`https://mcp.herenook.com/mcp`). You sign in with your HereNook account and choose what Claude may do: read your Nooks, change drafts, and publish. Publishing is a separate permission you can leave off.
- **Three skills:** `set-up-a-nook` (interview, research, plan, build, preview, publish), `change-a-nook` (everyday changes such as hours, prices, a holiday notice) and `check-a-nook` (compare a live Nook with the business's current web presence and list what's out of date).
- **Three commands:** `/herenook:new`, `/herenook:change` and `/herenook:check`.

## What the HereNook tools can do on your account

You choose at sign-in whether Claude may read your Nooks, change drafts, and publish. Claude asks before it publishes. With those permissions, the tools can:

- **Publish:** put a Nook or an article live on the web, update a live one, and set or change a Nook's web address. Once the new address is live, the old one stops working, and a name can move from another of your Nooks. Customers who follow the business may get a notification about a new post.
- **Delete, replace and take down:** take a live Nook off the web, delete Nooklets or sections from a draft, and replace its text, prices, lists and links. No tool deletes a Nook, an article, a photo or your account.
- **Change something live at once, without publishing:** booking hours, switching a Nook's own design on or off or removing it, and whether a live Nook shows on Google.
- **Send, and change access:** email an owner a link that hands a Nook over to them. Only HereNook's own team has this tool.
- **Pay:** nothing. No tool can spend, charge or move money. The tools can edit the prices and payment instructions a page shows, such as the e-transfer address on a sign-up.

Building with Claude is part of HereNook's Paid plan. A Free account can't connect. A new account starts with a free month of Paid.

## Install

**Claude app:** find HereNook in Claude's directory and add it. Then open **Connectors**, choose **HereNook** and connect: HereNook's sign-in page opens, you sign in and click Allow. Start a chat and say what you want in plain words, for example: "Set up a Nook for Sunrise Bakery in Abbotsford."

**Claude Code:** install the plugin from the directory, then type `/mcp`, choose **herenook** and sign in. To add only the connection: `claude mcp add --transport http herenook https://mcp.herenook.com/mcp`.

## Try asking

- "Set up a Nook for Willow Bend Pottery in Mission, BC. They sell hand-thrown mugs and run weekend classes."
- "On my Nook, we're closed on December 25 and 26, and open 10 to 4 on the 24th."
- "Check my Nook against my Google listing and tell me what's out of date."

## What it sends, fetches and keeps

- **Sends:** the business details, text, photos and files you ask for, to HereNook at `https://mcp.herenook.com`, over your own signed-in connection. If you've connected Pixabay in HereNook, HereNook sends it your stock photo searches.
- **Fetches:** Claude uses its own web search and page reading to look up the business and others in its trade. HereNook fetches photos from the public pages and links that you or Claude choose.
- **Runs:** no scripts or programs of its own. In Claude Code, adding a file from your computer runs one upload command. If the file is too big or the wrong type, Claude may make a smaller or converted copy first.
- **Keeps:** nothing itself. Your Nooks stay in your HereNook account until you delete them.

## If something doesn't work

- **The HereNook tools are missing:** HereNook isn't signed in yet. Connect it as in Install.
- **HereNook says building with AI apps is part of Paid:** see your plan in HereNook, under **Settings**, then **Plan and billing**.
- **Anything else:** HereNook gives the reason and the fix each time it refuses something. If that doesn't help, write to support@herenook.com.

## Turn it off

In the HereNook Studio, open **Settings**, then **AI apps**, and turn off the app. Its access ends straight away.

## Files

| File | For |
|---|---|
| `.claude-plugin/plugin.json`, `.mcp.json` | The plugin's details and its one connection |
| `skills/` | The skills |
| `commands/` | Claude Code slash commands |
| `skills/set-up-a-nook/references/nooklets.md` | The Nooklets and their fields, made from HereNook's own list |

Support: support@herenook.com · Privacy: https://herenook.com/privacy · Terms: https://herenook.com/terms
