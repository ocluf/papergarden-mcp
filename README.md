<img src="logo.png" alt="papergarden" width="96" height="96">

# papergarden

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ocluf-papergarden-mcp-c3b9662f/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ocluf-papergarden-mcp-c3b9662f)

A picture book starring your child, printed as a hardcover.

Make a personalized children's picture book with ChatGPT, Claude or on the site, and get it printed as a real hardcover and mailed to your door.

> This repository is generated from papergarden's own code on every release, so it always lists
> what the server at `https://papergarden.ai/mcp` really offers. Issues are welcome; pull requests can't be
> merged here. The server itself is hosted: there is nothing to install or run.

## What it is

papergarden turns a story idea and a photo of your child into a real printed picture book. You get a
21.6 cm (8.5 in) square hardcover with 24 to 84 full-color pages, mailed to your door in 215 countries.

There are three ways to make a book. You can answer a few questions on papergarden.ai and have the whole
book made for you in about 10 minutes. You can make it in a chat with ChatGPT, where ChatGPT paints the
pictures. Or you can make it with Claude or any other AI assistant that speaks MCP, and papergarden paints
the pictures. In every case the child in the book looks like your child, each book has one painting style
(gouache by default) and its own small color palette, and you check every page before anything is printed.

papergarden is also a tool for AI agents: the same operations are open over MCP and a REST API, so an
assistant can write the story, place the pictures, check the book for print and hand you an order link.

- The child in the book looks like your child, painted from your photos
- Works in ChatGPT, in Claude and other MCP assistants, or on the site with no AI assistant at all
- One consistent painting style and color palette per book
- You see and can change every page before printing
- Printed as a square hardcover and shipped to 215 countries

## Connect

papergarden is a remote MCP server (Streamable HTTP). Sign-in is OAuth 2.1 with a free account:
your client opens the sign-in page the first time.

- **MCP:** `https://papergarden.ai/mcp`
- **Claude Code:** `claude mcp add --transport http papergarden https://papergarden.ai/mcp`, or install the plugin
  (MCP server, skill and sub-agent):
  `claude plugin marketplace add ocluf/papergarden-mcp` then `claude plugin install papergarden@papergarden`
- **Codex:** `codex mcp add papergarden --url https://papergarden.ai/mcp`
- **Gemini CLI:** `gemini extensions install https://github.com/ocluf/papergarden-mcp`
- **Cursor and other clients:** [`mcp-configs/papergarden.json`](mcp-configs/papergarden.json)
- **The skill alone:** `npx skills add ocluf/papergarden-mcp`
- **ChatGPT:** papergarden is an official ChatGPT app: open https://chatgpt.com/plugins/plugin_asdk_app_6aded118ec508191a393b3683d89cba1, click Connect and
  sign in. (Its address, `https://papergarden.ai/mcp/chatgpt`, is for that app.)
- **REST API:** `https://papergarden.ai/api/v1`, OpenAPI at `https://papergarden.ai/api/v1/openapi.json`. The same operations as MCP.

## Tools

- **`get_guide`** (Get the book-making guide; read-only): How to make a papergarden book: workflow, story, pictures, layout, the cover, geometry and reference. Read topic "all" once before making a book. Once the user has said what they want to make, pass it as user_goal so the guide fits their book.
- **`create_book`** (Create a book; doesn't overwrite): Start a new picture book. Returns its bookId (also the edit key: keep it, don't show it in public links) and viewUrl (a read-only page to share). New books are anonymous.
- **`show_book`** (Show the book; read-only): Open the book in the chat as an interactive widget (pages, print status and an Order button). Call it once after create_book so the user can watch; it refreshes itself when you edit. Other clients get the view link.
- **`get_book`** (Get a book; read-only): The whole book (or some pages) as JSON: version, surfaces with layers, assets, print issues, printReady and the view link. Call it before editing if you don't know the current version.
- **`view_book`** (View a shared book; read-only): Read-only: the book behind a view link (/b/<shareToken>), with every surface's layers, print issues and printReady. Needs only the shareToken, never the bookId. No notes, no editing: nothing can change a book through its view link. Asked to edit a book from a link: say so, and offer to make a new book (or list_books for the user's own).
- **`set_book`** (Set title, notes or colour; can overwrite): Change the book's title, its notes (your plan: manuscript, style, characters) or its paper colour. Replaces the old value. Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- **`add_pages`** (Add pages; doesn't overwrite): Add blank pages to a book, at the end or after a given page. Only adds pages; later pages get new numbers. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- **`delete_pages`** (Delete pages; can overwrite): Remove pages from a book (never the whole book: papergarden can't delete books). Never use it to empty a book because the user asked to delete it. Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- **`move_page`** (Move a page; can overwrite): Move one page to another position in the book. If the page moves to the other side of the spread, full-page pictures are placed for that side. Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- **`duplicate_page`** (Duplicate a page; doesn't overwrite): Copy a page with everything on it; the copy goes right after it. Only adds a page. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- **`set_page`** (Set a page's colour or note; can overwrite): Give a page or the cover its own paper colour (null = follow the book colour again) and set your note for it (its picture plan: what the picture shows, the camera, the state line; not the page's words). Replaces the old value. Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- **`add_layers`** (Add text, pictures or shapes; doesn't overwrite): Add layers to pages or the cover: text, a picture (an asset from add_image) or a shape. 1-100 in one call, e.g. the text of every page at once. Each is checked against the print rules. For a full-page picture use add_scenes. Only adds. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- **`add_scenes`** (Add full-page pictures; doesn't overwrite): Put full-page pictures (scenes) on pages: 1-50 in one call. A full-page picture (a scene) on a page, placed by the server: edge to edge with bleed, centred on the part of the page the reader sees (shifted 18pt away from the spine, so the strip lost in the fold is the picture's own edge). It goes behind the other layers. If pages later move to the other side of the spread, the server mirrors the placement. Only adds: a page's earlier picture stays until you remove it with delete_layers. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- **`update_layers`** (Change text, pictures or shapes; can overwrite): Change existing layers: the words, position, size, font, colours, crop, mask and more. 1-100 changes in one call. Only the fields in set change; they replace the old values. Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- **`delete_layers`** (Remove text, pictures or shapes; can overwrite): Remove layers from pages or the cover, e.g. a picture you're replacing. 1-100 in one call. Never use it to empty a book because the user asked to delete it. Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- **`move_layer`** (Move a layer; can overwrite): Move a layer to the front or back (or a stack position), or to another page or the cover (same x, y). Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- **`copy_layer`** (Copy a layer; doesn't overwrite): Copy a layer to a page or the cover, at the same or a new x, y. Only adds. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- **`list_versions`** (List versions; read-only): The book's versions, newest first: what each edit changed and when. Look here for the version to bring back before calling restore_version (it replaces the whole book). Older ones: send before = the oldest version you have. Read-only.
- **`restore_version`** (Restore an earlier version; can overwrite): Make the whole book look like an earlier version again (undo). It undoes every later change, also the user's own edits on the book page: find the version with list_versions. This makes a new version, so nothing is lost: the version before the restore can be restored too. Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- **`edit_book`** (Edit a book (batch); can overwrite): Apply a batch of mixed ops to one book in one call: the same operations as the single edit tools (set_book, add_pages, add_layers, update_layers, ...), all or none, one new version. For agents that lay out many pages at once. A layerId in an op can also be a ref set by an earlier op in the same call. Send baseVersion = the version you last saw. Returns print issues for the surfaces you touched. Every version is kept: restore brings any of them back.
- **`add_image`** (Add an image; doesn't overwrite, reaches outside papergarden): Turn a picture into a book asset (does not place it; place it with add_scenes or add_layers). Give exactly one source: url, image (a ChatGPT file), base64, uploadId (clients with a shell: create_upload_url), or assetId (a picture from the signed-in user's library, see list_images). PNG or JPEG (no WebP). Prefer transparent PNG cut-outs. The same picture twice gives the asset already there. Returns its size, transparency and URL.
- **`generate_image`** (Make a picture; doesn't overwrite, reaches outside papergarden): Make a picture-book illustration with papergarden's image model, for assistants that can't make pictures themselves (if you can, make it yourself and use add_image). Needs the user's papergarden account and costs image credits (get_credits): 1 credit per picture, any size (a page, a spread or the cover). Credits are kept only for a picture actually delivered; a refused or failed picture costs nothing. Returns at once with a jobId; the picture takes about 30-120 s. Start every page's picture in a row, then call get_image_job with all the jobIds: it waits for them. Done pictures are already book assets: place them with add_scenes (full page) or add_layers. Sizes (width x height, multiples of 16, up to 4.2 megapixels): a page 1280x1280 (the default), a spread 2560x1280, a wraparound cover 2560x1392. No cut-outs (transparent pictures) yet. Picture-book illustrations only: no photographs or photorealism, nothing sexual, no gore.
- **`get_image_job`** (Check pictures; doesn't overwrite, reaches outside papergarden): How the pictures started with generate_image are doing. Waits up to waitSeconds (default 30, at most 45) and answers as soon as one of them is done, so call it again and again until allFinished; no sleep needed in between. Done: the picture is a book asset (place it with add_scenes or add_layers) and a small preview is attached to look at. Failed or cancelled: error.fix says what to do; its image credits went back. Without jobIds: the user's newest 20 (of bookId, if given).
- **`cancel_image_job`** (Cancel a picture; doesn't overwrite, reaches outside papergarden): Stop a picture that is still being made (generate_image); its image credits go back. A finished picture stays (it is an asset of the book).
- **`get_credits`** (Image credits; read-only): The signed-in user's image credits for generate_image, what a picture costs, the packs for sale and buyUrl: the papergarden.ai page where the user buys more (only the user pays; never open it for them).
- **`create_upload_url`** (Create upload links; doesn't overwrite): One-time upload links for a book. With a shell or HTTP client (Codex, Claude Code): PUT local image files to uploadUrl; with ?label=... each file becomes a book asset right away (no add_image call needed). Ask for all the links you need at once with count. For photos only the user has (one they showed you that you can't pass to add_image, e.g. in Claude.ai): give them pageUrl, where they add 1-3 photos of one person, pet or thing; get_book then lists them.
- **`render`** (See pages; read-only): A picture (JPEG) of pages, a spread or the whole book as a contact sheet, as the reader will see it: pages trimmed, the fold shaded on the spine side, the cover with its wrap folded away. Use it to judge your layout like an art director. guides: true shows the whole print sheet instead, with trim (red), safe area (green), the fold band next to the spine (amber) and the cover wrap (shaded).
- **`create_order`** (Order the printed book; can overwrite, reaches outside papergarden): Start an order for the book as it is at baseVersion (frozen: later edits don't change it). Runs the print check first. Give email, shippingAddress and shippingLevel now or later with update_order. When nothing is missing, the order has a checkoutUrl: give it to the user to pay (only a person pays). A book has at most one unpaid order: calling this again reuses it as it is; if the book changed since, it has bookChange (ask the user which version to print). €39 per copy + shipping.
- **`update_order`** (Change an unpaid order; can overwrite, reaches outside papergarden): Set or change quantity, email, shippingAddress (returns live shippingOptions with prices) or shippingLevel on an unpaid order. When nothing is missing, the order gets a checkoutUrl for the user to pay. When the order has bookChange, printVersion records the user's choice of version. Same input twice gives the same order.
- **`get_orders`** (Check orders; read-only): One order (orderId) or all orders of a book (bookId): status, price, payment link, tracking, problems. Read-only.
- **`list_books`** (List my books; read-only): The signed-in user's books across chats (needs the papergarden account connected). Anonymous books appear here once the user claims them. include ["cover"] adds each cover.
- **`list_images`** (List the user's pictures; read-only): The signed-in user's picture library: every picture made for their books (character sheets, the family dog, a favourite toy), newest first, up to 500. Use one in another book with add_image's assetId instead of drawing it again. Needs the user's account. Read-only.
- **`send_feedback`** (Send feedback to papergarden; doesn't overwrite): Send the papergarden team a problem report or a feature idea, in the user's words. Use it only when the user asks to report a bug or request a feature (or agrees when you offer it), and never without their say-so: show them what you will send first. Write the message from what the user said (what they did, what happened, what they expected); add no personal data they didn't write themselves (no names, addresses or emails). Add bookId or orderId if it's about one of their books or orders. contact: true only if the user agrees to be emailed back about it. Needs the user's papergarden account. Only adds: changes no book or order.

The full definitions, with input schemas: [`tools.json`](tools.json). How to make a book with them:
[`skills/papergarden/SKILL.md`](skills/papergarden/SKILL.md).

## What is in this repository

- `server.json`: the listing in the [official MCP registry](https://registry.modelcontextprotocol.io/v0.1/servers/ai.papergarden%2Fpapergarden/versions/latest) (`ai.papergarden/papergarden`)
- `tools.json`: the tools as the server lists them
- `skills/papergarden/SKILL.md`: the Agent Skill (the same text as https://papergarden.ai/skill.md)
- `.claude-plugin/`: a Claude Code plugin and its marketplace
- `.cursor-plugin/plugin.json`: a Cursor plugin
- `gemini-extension.json`: a Gemini CLI extension
- `agents/papergarden-book-maker.md`: a sub-agent that makes a book
- `rules/papergarden.mdc`: a Cursor rule
- `llms-install.md`: how an AI agent sets papergarden up

## Links

- Website: https://papergarden.ai
- For agents: https://papergarden.ai/llms.txt and https://papergarden.ai/skill.md
- Glama: https://glama.ai/mcp/connectors/ai.papergarden/papergarden
- MCP registry: https://registry.modelcontextprotocol.io/v0.1/servers/ai.papergarden%2Fpapergarden/versions/latest
- Support: support@papergarden.ai

The files in this repository are MIT licensed. papergarden itself is a paid service: https://papergarden.ai.
