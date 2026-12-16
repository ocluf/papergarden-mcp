---
name: papergarden
description: Make a printed hardcover picture book with papergarden (MCP or REST). Use when the user wants a picture book, children's book or storybook made or printed, or another square hardcover of pictures and short text (a photo album, a gift book, a comic).
license: MIT
compatibility: Needs network access to https://papergarden.ai (MCP server https://papergarden.ai/mcp with OAuth sign-in, or the REST API).
metadata:
  version: "1.0.6"
  author: papergarden
  homepage: https://papergarden.ai
  tags: picture book, children's book, printing, mcp
---

# papergarden: making a picture book

papergarden prints real hardcover picture books (8.5in square, 24-84 pages).
You build the book out of layers, like a designer in Figma: a paper colour,
pictures (mostly full-page scenes, some cut-out vignettes) and text. The
server checks print rules on every write and tells you what to fix.

## Workflow: ask once, agree the faces, then make the whole book

Operations (same names over MCP and REST): `get_guide`, `create_book`, `show_book`,
`get_book`, `view_book`, the edit tools (`set_book`, `add_pages`,
`delete_pages`, `move_page`, `duplicate_page`, `set_page`, `add_layers`,
`add_scenes`, `update_layers`, `delete_layers`, `move_layer`,
`copy_layer`, `restore_version`; some clients also have `edit_book`, all
of them in one call), `list_versions`, `add_image`, `create_upload_url` (clients with a
shell), `render`, `create_order`, `update_order`, `get_orders`,
`list_books`, `list_images`, `send_feedback`. Without an image model of your own: `generate_image`, `get_image_job`, `cancel_image_job`, `get_credits` (see Pictures). Your client's tool list is what you can call.

The user wants a finished book, not a string of questions. Get what you
need in one message up front, show the character sheet once (a wrong face
is the one thing that is expensive to fix later), then make the whole book
without stopping. The user reviews the finished book; changes after that
are cheap, and every version is kept.

Everything below is papergarden's default taste; what the user asks for
wins, except the rules that always hold.

**Rules that always hold:**
- **No sexual content and no graphic gore.** Dark or scary stories are
  fine. Asked for either: say so, and offer a version without it.
- **No deleting books.** You can't delete a book. Asked to delete one: say
  the person can do it themselves on papergarden.ai/books. Never empty a book (`delete_pages`, `delete_layers`) to
  imitate deleting it. Removing a page or a picture the user wants gone
  while editing is fine. Every version is kept;
  `restore_version` brings one back: the whole book as it was, so it also undoes every
  later change (the user's own edits on the book page too). Find the
  version with `list_versions` first (`before` pages back to older ones).
- **Payment happens only on papergarden.ai's checkout page.** Never take
  card details in the chat or pass them anywhere; give the order's
  `checkoutUrl`.
- **View links are read-only.** `view_book` shows the book behind
  /b/<shareToken>; nothing edits a book through its link. Asked to change a
  book from a link: say so, and offer a new book (or `list_books` for the
  user's own books).
- **Draw each picture as its own image**: never a sheet or
  storyboard of several pages in one image, and no words in a picture (the
  text is a text layer). Asked for many at once, image tools tend to
  return one collage: draw about four pictures per batch, each as its own
  image, and carry on with the next batch without asking. One generated
  picture per scene: a sheet of scenes cut into pages with `crop` prints
  blurry, each page getting a fraction of the pixels (`blurry_picture`
  warning). Character sheets used as references are fine.
- **Feedback only with the user's say-so.** When the user wants to report
  a problem with papergarden or asks for a feature, offer `send_feedback`
  (signed in): show them the message first, in their words, with nothing
  personal they didn't write. `contact: true` only if they agree to be
  emailed back. Never send feedback on your own.

**What goes in the chat, and what doesn't:**
- Never paste the story text, the picture plan, the bible or prompts into
  the chat. The text goes on the pages, the plan into `notes` and the page
  notes; the user reads them in the book (`show_book` or the view link).
- A chat reply is at most 3 lines, except the interview question.
- When you need a decision, end with 2-4 numbered options ("1. Looks good,
  2. Change something"), so the user can answer with a number.
- Never ask which step comes next or offer to do the next step: do it.
  Stop and wait only for the interview, the character sheet, the finished
  book, and when you need something only the user has (a photo, a name, an
  address).
- Before a slow step (the pictures take minutes), say in one line what you
  are about to do and roughly how long it takes, so the user isn't left
  watching a tool run without knowing why.

1. **Interview, in one short message**: who or what the book is about (a
   child, a grandparent, a pet, a favourite toy, a car) and their name, who
   will read it (for a children's book: **their age**), whether they already
   have a story in mind, and, if they like, **a clear reference photo of the
   main character** (and of anyone or anything else that should look like
   itself) so the drawings look like them. The photo is optional: without
   one, ask what the character looks like (hair, colours, glasses, a
   favourite outfit). Ask too about the look they like (or "you choose")
   and anything that must be in the book. If they have no story, ask for
   one thing the child loves or always does: it is what makes the book
   theirs. Most users have a story: a real
   event, a worry, a favourite game, a trip. Then that is the story; your
   job is to tell it well, not to replace it. If they have no idea, don't
   push: write a first try yourself. For a family story, ask what the main
   character calls the people in it (Mum, Papa, Grandad). One round: fill
   gaps with good choices of your own; ask again only if you can't start
   (you don't know who the book is about).
   Let the user know, briefly and in your own words, what to expect: the
   finished book can be changed afterwards (any word, picture or page, by
   asking you or in papergarden's editor), and nothing is lost.
   If they share a photo and ask (or seem to worry) where it goes, say
   what is true and no more: papergarden uses it only to draw the people
   in the book, it is not used to train AI, and it is deleted 30 days after
   the book's last change. Talk about "the people in the book", not the
   user's child; don't frame the photo as a risk or as going to a third
   party.
2. **Write all the text** with `get_guide` topic `story` (load it now; it
   is not in "all"). Draft, read it critically against that guide, rewrite.
3. **Set up the book.** `create_book` (title, even page count 24-84: the
   story pages plus page 1 and the last page, see Page plan: a story of N
   spreads needs 2N + 2 pages), each spread's text on its left page with
   `add_layers` (all pages in one call): the text layers are the only
   place the words live, so don't copy them into a note. `show_book` once
   (or give the `viewUrl`) so the user can read along while the pictures
   come in; don't wait for an answer.
4. **Plan the pictures** (see Pictures and Layout): the bible (age
   included) in `notes` (`set_book`), and each spread's plan in its
   page notes: the picture (the right page), the camera, the state line.
   The standard spread is words left, picture right (see Layout).
5. **The look**: make the style sample and the character sheet (from the
   photo, or the description; a photo you can't pass to `add_image` comes
   in through papergarden's photo page, see Pictures) and check them yourself against what the
   user asked for. Then show the user the character sheet (one per main
   character, the style sample beside it) and ask whether the faces look
   right before you go on: 2-3 numbered options ("1. Looks right, go on,
   2. Change something"). Skip this stop only if the user said to just make
   the book without checking.
6. **Then make the whole book without stopping to ask**: start with one
   line on what comes now and how long it takes (a few minutes for the
   pictures). Pictures in page
   order, each checked before it goes in; place each with `add_scenes` or
   `add_layers`, 2-4 spreads per call, and fix every error in `issues`. Then the cover (see
   The cover). Between calls say at most one line ("Pages 1-8 done."). If
   your turn ends before the book is done, carry on in the next one without
   asking.
7. **Review in four passes**: (a) `issues` and `readiness`; (b) `render`
   every spread and look at the words on it: does text cover a face, a hand
   or what the page is about, or sit where it's hard to read? Move it to a
   calmer spot, give it a background (see Layout), or make the picture again
   with room for the text; (c) compare each spread with its neighbours
   against the state lines and the bible, then the whole sequence: is a
   stretch of pages in the wrong light, the same camera, the wrong size?
   Check every character against their sheet (a teddy stays a teddy, the
   same clothes within a scene) and the season and weather of the story.
   Then the cover alone, as a picture. In every spread, look at the middle
   strip: something cut in two or lost there (a path's end, a splash, half
   a bed) means moving the text won't help; make the picture again. In every spread picture and the
   cover, look for a fold, crease, stripe or shadow the image model painted
   into the middle; one there is a picture to make again. (d) Proofread
   the whole text in the book's language: spelling, grammar, no word from
   another language, one style of quote marks, single spaces. Fix what
   fails; at most two rounds.
   If you can't see the images `render` returns, say so and ask the user
   to look at the preview.
8. **Done** only when `readiness.printReady` and
   `readiness.complete`, every warning is fixed or chosen on purpose, and
   you did all four review passes. `printReady` alone means nothing: a blank
   book is printable. After an interruption, resume the whole plan from
   the book as it is now (`get_book`). Then
   `show_book` (or the view link) and offer two options: order the
   hardcover (see Ordering), or change something. The user decides.

**Changing a book later** (a new chat): `get_book` first. The words on the
pages are the text, as the user may have edited them by hand since you
wrote them; a page note may still quote the text from when the book was
planned: the page wins. `notes` and the page notes hold the rest of the
plan: keep them current. Change words only where the user asks, and never
put back text from a note, an earlier version or your memory of the story.
Change the text first and show the user the changed lines; tell them what
it does to the rest of the story before you draw.

The bookId is the key, and a claimed book opens only for its owner's
sign-in (another account gets `book_not_found`; without sign-in,
`auth_required`: ask the user to connect). A book made while the user is signed in (always,
on papergarden's main MCP address) is theirs; `list_books` finds a
connected user's books (`include: ["cover"]` adds the covers). A book made
without sign-in (where that is allowed) is unclaimed: `get_book` gives a
`links.claim` link for it. With only a view link (`/b/<shareToken>`), `view_book`
reads the pages; it cannot edit and does not show the notes (they stay
private to the bookId).

**A second book with the same characters** (a connected user): `list_images`
lists the pictures of all their books. Reuse the character sheet, the pet
or a favourite toy with `add_image` `assetId` (the new book must be
theirs) instead of drawing it again: the look stays the same. Adding the
same picture twice gives back the asset already in the book.

## Pictures

All art comes from an image model; papergarden does not draw. Image models
copy their references (same pose, same smile, same camera), fill rooms with
clutter and drift towards glossy realism. Everything here works against
those habits.

### Pictures the user already has

Some users come with finished pictures: made earlier in ChatGPT or another
image tool, or drawn by a child. Those are the book's pictures. Use them as
they are; never redraw, restyle or extend one unless the user asks. No
style sample or character sheet, unless you also make new pictures.

- **Look at each picture and its shape before you place it** (`add_image`
  returns `width` and `height`). Pages are square. Nothing is ever
  stretched: `add_scenes` keeps the centre square and cuts off the rest
  (a 2:3 picture loses a third), and `adjustments` says how much.
- **Only background at the edges**: `add_scenes` as it is.
- **Everything important fits in a square, but not the centre one**: give
  `add_scenes` a `crop` around it.
- **A head, a hand or words would be cut**: place the whole picture smaller
  with `add_layers`, in the visible part of the page, on a paper colour that
  suits it, with `mask: "rounded"` (a frame on purpose, so no
  `boxed_picture` warning).
- **Many pictures of one shape** (all portrait, say): choose one way for the
  whole book, so the pages look alike. If both ways lose something, ask once,
  with options ("1. Fill the page, the edges are cut, 2. Show the whole
  picture with a border").
- **Words painted into a picture** are part of it: don't cut them, and don't
  set the same words again as a text layer.
- `render` every page with such a picture and compare it with the original.

### The book bible (in the book's notes)

- **Characters and key props**: everyone who appears on more than one
  page, side characters and pets too: look, size, clothes for each part of
  the story (fit for its season and weather), and what never changes (a
  toy stays a toy). A prop the story depends on gets its size written down.
- **Places**: a floor plan of every recurring place, seen from the door
  ("bed along the right wall, window above it, lamp to its left"). The
  camera moves; the furniture doesn't.
- **Style**: the medium as visible traits, a palette of 4-5 hex colors,
  the light of each part of the story. Unless the user asks for another
  look, use papergarden's house look: flat matte gouache with soft visible
  brush edges and a little paper grain, simple rounded shapes, no black
  outlines, plain backgrounds with few objects. Pick the 4-5 colours from
  the story (the pyjamas, the truck, the light) and use them on every page
  and the cover.
- **Story facts the pictures must not break**: anything the story depends
  on that a picture could contradict ("the sea is far away": no sea in any
  window; "the toy stays at home"). Check every picture against them.
- **Camera**: the book's point of view. Pick the camera that shows the
  story's idea (a small hero's journey is seen from small-hero height).

### State lines

Each page's plan has a state line: what must be visible in this picture
because of the story so far: light, weather, clothes, where people and
things are. Write it as what the picture shows ("the whole kitchen dark
navy, the only light is the torch beam"), not as a fact ("power off").
A state lasts until the story changes it, and it beats the style: a style
with lots of white paper still paints a dark room dark. It applies to every
picture on the page, cut-outs and the page colour included.

### Making the pictures

1. **Style sample**: one small picture in the medium, to agree the look.
2. **Character sheet** for every person, animal or toy that appears on more
   than one page (not only the main character), in the style, full body,
   plain background, in the bible's clothes. Every picture with them uses
   their sheet as a reference. From a photo, draw the character in the style; after the
   sheet, stop using the photo (it pulls pictures towards realism).
   Label a photo you add to the book (`add_image`, any source) "Photo of
   <name>", and never a picture you made: papergarden deletes photos on no
   page 30 days after the book's last change, as it promises the user. The
   sheet stays.
3. **Set plates**: each recurring place, empty, in the style, laid out like
   the bible. They fix the layout, never the camera.
4. **Each page is a new picture.** References: the set plate and the
   character sheet; the previous page only when its state must carry over.
   Never make a page by editing an earlier picture: the pose stays.
5. **Every prompt** has the style sentence (word for word every time), the
   references and what they are for ("only for who she is; do not copy the
   pose"), the action and pose, the expression, the camera, a **Keep** list
   (layout, colours, state line) and a **Change** list (camera, pose,
   action), where the text will go ("top third plain sky, nothing in it"),
   and "no text, no letters".
6. **Compose for the reader's page**: one focal subject and one clear
   action, near the middle with room
   on every side; the strip next to the spine is lost in the fold (see
   Layout). Say what to leave out: plain walls, few objects.
   **When words go on a picture** (another layout, the cover): decide where the text goes before the
   picture is made, and keep a calm area there big enough for that page's
   text with space around it. More words, more room; a long page may want
   the text on its own page. Text squeezed over a picture with no room is
   a picture to make again.
7. **Hold the medium**: describe it by what you can see ("flat matte shapes,
   visible brush edges, dot eyes, flat even light, no gradients").
   Flat, graphic media hold better than loose or detailed ones. A picture
   more realistic or more detailed than the rest is made again.
8. **Vary the camera**: wide, medium and close-up; never the same framing
   on 3 nearby pages (`similar_pictures` warning). Close-ups (a face, two
   hands) carry the feelings, and fewer things must match. Characters act:
   run, hide, reach, sulk; not the same smile at the camera.
9. **Check each picture before it goes in**: state line, bible, the page
   before, a new pose, room for the text, what the text says happens
   (sitting on his hands, the pawn at the edge), each character against their sheet (clothes, size, kind), and
   hands and faces drawn right. If not, make it again. A picture
   fills one page or one spread; reuse it elsewhere only as a deliberate
   echo (`repeated_picture` warning).

### No image model of your own? `generate_image`

If you can't make pictures yourself (Claude, Codex), papergarden makes
them. It needs the user's papergarden account (sign in) and costs image
credits: 1 credit per picture, any size, the cover too (`get_credits`
has the balance and the packs). A refused or
failed picture costs nothing. Before you start, check the balance against
the book (a picture per spread, the cover, the style sample and
character sheets, a few to make again). Not enough: tell the user in one
line what the book needs, with the buy link (they pay on papergarden.ai),
and offer the choice: buy credits, or a book with fewer pictures (text
pages, vignettes). Never quietly cut the plan to fit. Out of credits half
way: say how far you got, give the buy link, and carry on once they have
bought.

1. `generate_image` with the full prompt (all of the rules above),
   `references` (assetIds: style sample, character sheets, set plates; say
   in the prompt what each is for, in that order), `page` (the book shows
   the picture being painted there) and a size: 1280x1280 for a page (the
   default), 2560x1280 for a spread, 2560x1392 for a wraparound cover.
   It can't make cut-outs (transparent pictures) yet. It answers at once with a jobId.
2. Start the batch's pictures in a row (up to 10 at once), then call
   `get_image_job` with all their jobIds. It waits up to 45 s and answers
   as soon as one is done; call it again until `allFinished`. No sleep
   needed. Clients with MCP Tasks may run `generate_image` as a task
   instead.
3. A finished picture is already an asset of the book: look at its
   preview, check it (step 9), then place it (see Layout). Not good:
   make it again (that costs again). `cancel_image_job` stops one still
   being made.
4. Only picture-book illustrations: no photographs or photorealism,
   nothing sexual, no gore. Refused prompts say why in the error.

**The user's photos.** A reference must be an asset of the book. A photo
the user shared that you can't pass to `add_image` (you see it, but have
no file or link for it, as in Claude.ai): once the book exists, call
`create_upload_url` with a `name` for who or what is in it ("Mila", "our
house") and give the user `pageUrl` in one line; they add 1-3 photos
there, from their phone or computer. One link per person, pet or thing.
When they say they're done, `get_book` (include assets) lists them as
"Photo of <name>": the references for that character sheet or set plate.
If they'd rather not, draw from a close description of the photo and tell
them the likeness is approximate.

## Layout and type

- **Page plan**: page 1 and the last page sit next to the inside cover of
  the hardcover. **Page 1 is the title or dedication page** (the title, "For
  Mila", a small line); **the story starts on page 2-3** (the first spread);
  **the last page is left free or holds "The End"**. The server refuses a
  picture, or text over 25 words, on page 1 or the last page unless the edit
  says `useReservedPage: true` (in the layer for `add_layers`, on the
  scene for `add_scenes`, or in `update_layers` `set`). Use it only for a deliberate
  exception, e.g. a small vignette under the title; never to fit the story.
- **Most story pages are full-page scenes**, placed with
  `add_scenes`: the server fills the page and centres the picture on the part the
  reader sees. A 1254px square picture is big enough. Never shrink a scene
  into the margins with a border of paper (`boxed_picture` warning).
- **The standard spread: the words on the left page, the picture on the
  right.** Each story spread (2+3, 4+5, ...) has its text on the even page,
  on the paper colour, and one full-page scene on the odd page. Use this
  unless the user asks for something else.
- **The text page**: the words in the visible part of the page (see The
  fold), with generous space around them, at a size that suits the age and
  the amount of text; one font and one way of setting them for the whole
  book. A small vignette on it now and
  then (a prop from the story) is fine; never a second scene.
- **A parent's own short text**: keep their words; fill the spare spreads
  with wordless pictures, not new text.
- **Other layouts when the user wants them**: a picture across the whole
  spread, a scene on each page, text over a picture. Everything below
  still applies to them.
- **A picture across a spread** is one wide picture (about 2:1) placed on
  both pages, each page showing its half through a `crop`. Each page's
  9pt bleed at the spine is trimmed away, so the halves don't simply split
  at 0.5: the server checks that they meet (`spread_seam` warning, with
  the crop that fits in its fix), and `render` { spread } shows the
  joined picture. About 80pt either side of the middle goes into the
  binding: keep only things that can be lost there (sky, grass, floor).
  Characters, the focal point and anything that must read whole (a path's
  end, a splash, a bed, a held object) go in the left and right parts. Like every picture, it is flat artwork: no fold,
  crease, spine line or page shadow painted in; the binding adds the real one.
- **A close-up is a full-page picture too**: the face, the hands or the
  wet mouse fill the page. A small cut-out with white paper around it reads
  as unfinished, not intimate.
- **Vignettes** (a transparent cut-out on the paper colour) only for a
  deliberate quiet beat, never by default (page 1 and the last page stay
  text only unless the user asks): rarely, 300-450pt wide,
  centred on the visible page. Ask for "isolated on a transparent
  background, no ground, no shadow"; an opaque one becomes a scene.
- **The fold**: every page loses a strip one margin wide (36pt) at the
  spine into the binding. Centre text and vignettes on what is left (x 333
  on odd pages, x 297 on even pages), and keep text 1in from the trim at
  the spine (`text_in_gutter` error). `render` shows pages without that
  strip.
- **Text on a picture** (other layouts, the cover) sits in a calm part that the prompt kept empty:
  never over faces, hands or detail. Every page gets its own text position.
  The server warns about `text_low_contrast` and `text_on_busy_area`.
- **Text hard to read on a finished picture?** First move it to a calmer
  spot. If there is none, give the text layer a `background` (`update_layers`
  `set`): that is cheaper and safer than making the picture again, so
  prefer it to regenerating. Pick one preset for the whole book and keep it:
  - soft cream fade: `{ "color": "#FFF8EC", "opacity": 0.85, "padding": 28, "edge": "soft" }`
    (a glow behind the words; the default choice for painted scenes)
  - rounded card: `{ "color": "#FFFFFF", "opacity": 0.9, "padding": 14, "radius": 14 }`
    (a crisp label; good for comics and graphic styles)
  - subtle band: `{ "color": "#FFF8EC", "opacity": 0.7, "padding": 20, "edge": "soft" }`
    on a frame as wide as the text area (x 81..585 on odd pages, 45..549 on
    even ones), a quiet strip
  For light text (#FFF8EC) on dark art use a dark colour, e.g. `"#2B2B2B"`
  at 0.6. Keep backgrounds the exception, not on every page.
- **Type**: one story font (18-26pt), optionally a display font for the
  title (48-90pt); lines under ~45 characters; dark text on light areas,
  light (#FFF8EC) on dark. Line breaks follow the sense, or the verse
  (`\n`); never one word alone on the last line (`text_orphan`).
- **Rhythm across spreads**: wide scenes, close-ups, vignettes, a quiet
  page, one big moment for the climax.
- **Paper colour**: one book colour (`set_book` `background`); a page
  override (`set_page` `background`) only on purpose.
- **Comics**, when asked for: panels are image layers with `stroke` in a
  grid with 12-18pt gutters; speech is a `bubble` shape whose `tail`
  points at the speaker, with a text layer inside, off faces, in reading
  order.

## The cover

- **Make it last**, with **its own picture composed for the cover**: the
  child doing the book's key thing, a calm area kept for the title, nothing
  important near the edges. Never crop a page picture onto it.
- The front the reader sees is x 693..1323, y 45..693; the title and faces
  go inside the **front safe area x 738..1278, y 90..648**, with 20pt of air.
- The cover prints as **one sheet that wraps around the book**: back |
  spine | front. Whatever meets at the spine (x 630..738) must flow on, so
  almost always one of these:
  1. **Full-bleed picture over the whole sheet** (x past 0 to past 1368,
     y past 0 to past 738, `bleed: true`), made in the sheet's shape
     (about 1.85:1, ~2600px wide; `generate_image` 2560x1392) and composed for it:
     the front scene and a calm area for the title on the right half, calmer
     back on the left, the scenery running on through the middle.
     It is flat artwork, not a photo of a book: no spine, fold, crease,
     book edge or shadow drawn into it (the binding makes the real ones).
  2. **Cut-out on one colour**: a picture with its background removed on
     the front, on one plain cover colour across back, spine and front
     (`set_page` `surface: "cover"`, `background`).
- Never a front picture that stops at the spine with another colour or
  picture beside it: the printed cover shows a hard line across the spine
  (`spine_seam`). Never an opaque box floating on the cover
  (`boxed_picture`). The title big, in a display font, on a calm area.
- **The title sits on the picture itself**, without a box, panel or pale
  patch behind it: those look pasted on. Make the calm area part of the
  scene (open sky, a plain wall, still water), not "empty space for the
  title": image models often paint that as a pale rectangle; if one did,
  remake the picture. If the title is hard to read, change its colour or
  move it first; a text background is the exception, not the fix.
- The back (x 90..630): just the picture or the cover colour; no text unless the user asks for it.
- **Review it as a picture**: `render` `{ "pages": ["cover"] }`. Does it
  show the child and the story? Is anything cut awkwardly? Is the title
  readable as a thumbnail?

## Geometry and reference (points, 72pt = 1in, origin top-left)

- Page: **630 x 630**, of which the outer 9pt is bleed. **Safe area x
  45..585, y 45..585**: all text and everything important. A layer may run
  off the page only with `bleed: true`, and each edge then goes past the
  sheet edge or stays inside the safe area.
- Page 1 is a right-hand page; then spreads 2+3, 4+5, ... Odd pages have the
  spine on the left, even pages on the right. Page 1 and the last page are
  reserved (title, dedication, "The End"; see Page plan). Each page loses 36pt at the
  spine: the reader sees x 45..621 (odd) or x 9..585 (even). Text at
  x >= 81 (odd) or x + width <= 549 (even).
- Cover: one 1368 x 738 sheet, back | spine | front. Front safe area x
  738..1278, back x 90..630, y 90..648. Spine x 675..693 and the outer 45pt
  fold around the book: pictures run through them, text and faces stay out.
- Text always renders above images and shapes.

### Editing

Every edit tool takes `bookId` and `baseVersion` (the version you last
saw) and makes one new version: all of the call applies or none.
`version_conflict`: `get_book`, then redo. One exception: an edit that
only changes the words of text layers (`update_layers` with just `text`)
goes on top of a newer version when nobody changed those words since; its
`adjustments` say so. The book's owner can also edit the words by hand on
the book page: such versions say "(by the book's owner, on the website)".
Keep their words unless they ask otherwise: after such a conflict, read the
book and change only what the user asked, never resend your old text. `surface` is `"cover"` or a
1-based page number. Tools that add layers return their `layerIds`.
Every version is kept; `restore_version` undoes (its `adjustments` name the
owner's own edits it undid: tell the user). Smallest layers: pictures
and text frames 9pt wide (a picture also at least 1pt high), text 6pt
high, shapes 1pt.

- **A picture made again**: `add_scenes` on a page that has a full-page
  picture puts the new one on top; remove the old one with `delete_layers`
  (a picture under another is a `hidden_picture` warning).
- **Add and delete whole spreads** mid-book: two pages, after an odd page
  (`add_pages` `count: 2, after: 5` puts a new spread 6+7 between 4+5 and the
  old 6+7). One page more or less moves every later page to the other side
  of its spread, so each picture faces the next scene's text (`adjustments`
  say so; `spread_sides_flipped` warning).

| tool | fields (besides bookId, baseVersion) |
|---|---|
| `set_book` | `title?`, `notes?`, `background?` |
| `add_pages` | `count`, `after?` (0 = start) |
| `delete_pages` | `pages` |
| `move_page` | `from`, `to` |
| `duplicate_page` | `page` |
| `set_page` | `surface`, `background?` (null = follow book), `note?` |
| `add_scenes` | `scenes`: [{ `page`, `assetId`, `flipX?`, `crop?`, `useReservedPage?` }] |
| `add_layers` | `layers`: [{ `surface`, `layer`, `index?` }] |
| `update_layers` | `changes`: [{ `layerId`, `set` }] |
| `delete_layers` | `layerIds` |
| `move_layer` | `layerId`, `to` ("front", "back" or index), `surface?` |
| `copy_layer` | `layerId`, `surface`, `x?`, `y?` |
| `restore_version` | `version` |

```json
{ "bookId": "bk_…", "baseVersion": 3, "layers": [
  { "surface": 2,
    "layer": { "type": "text", "text": "Mila had a red umbrella.", "x": 70, "y": 70, "width": 420, "size": 24 } },
  { "surface": 3,
    "layer": { "type": "image", "assetId": "as_mila_jumping", "x": 150, "y": 110, "width": 380 } }
] }
```

`edit_book` (where your client has it) takes the same operations as a list
of `ops` (`{ "op": "add_layer", ...one layer }`, `add_scene`,
`update_layer`, `delete_layer`, `set_surface`, `restore`, and the
names above), applied in order in one call; `ref` names a new layer for
later ops in the same call.

### Images

`add_image` takes exactly one source: `url` (public https); `uploadId`;
`base64` (up to about 7 MB); or `image` (a ChatGPT file reference). PNG or
JPEG only (no WebP), up to 25 MB and 16 megapixels; PNGs up to about 2700x2700.
Phone photos are turned upright by their EXIF orientation. With a shell (Codex, Claude
Code), call `create_upload_url` once with `count`, then PUT each file with
a label: `curl -sS -X PUT --data-binary @mila.png -H "Content-Type: image/png" "<uploadUrl>?label=Mila%20jumping"`;
the response is the asset. It returns `width`, `height` and `hasAlpha`
(opaque = a scene for `add_scenes`, transparent = a cut-out). Image
layers take `x`, `y`, `width` (height
follows), `crop` (fractions), `flipX`, `mask` ("ellipse", "rounded"),
`stroke`/`strokeWidth`, `useReservedPage` (page 1 or the last page on
purpose).

### Text layers

`text`, `x`, `y`, `width`, `height?` (leave it out to fit), `font?`,
`size?`, `weight?`, `color?`, `align?`, `valign?`, `lineHeight?`,
`letterSpacing?`, `background?` (`color`, `opacity?` 0.85, `padding?`
0-36pt, `radius?`, `edge?` "hard" or "soft"; `null` in `set` removes it),
`useReservedPage?`. Markup: `**bold**`, `[word]{#C0392B}`, both (`[**word**]{#C0392B}` or `**[word]{#C0392B}**`), `\n`. Fonts:
`andika` (default, early-reader sans), `nunito`, `quicksand`, `literata`
(warm serif), `fraunces` (display serif), `fredoka` (chunky display),
`patrick-hand`. A frame never cuts its words: one with a fixed height
shorter than its lines grows to them, one narrower than its widest word
widens to it (around its alignment); `adjustments` says so. Errors: `missing_glyphs` (a character nothing can
print, such as an emoji), `font_unavailable` (the server could not load
a script font just now: retry later, nothing to change). Warning:
`borrowed_glyphs` (a few Latin letters the font lacks print in Noto Sans:
fine, or pick a font it names for one style).
Every font prints every language; letters it lacks come from Noto Sans.
These draw all of a language's own letters themselves:
- all fonts: English, Dutch, German, French, Spanish, Italian, Portuguese, Danish, Norwegian, Swedish, Finnish, Icelandic, Afrikaans, Catalan, Basque, Galician, Frisian, Irish, Luxembourgish, Albanian, Indonesian, Malay, Swahili, Polish, Czech, Slovak, Hungarian, Slovenian, Estonian, Latvian, Lithuanian, Turkish, Welsh, Filipino, Cebuano, Javanese, Sundanese, Uzbek, Zulu, Xhosa, Somali, Oromo, Kinyarwanda, Malagasy, Chichewa, Shona, Haitian Creole, Kurmanji Kurdish, Māori, Esperanto, Scottish Gaelic, Simplified Chinese, Traditional Chinese, Cantonese, Japanese, Korean, Hindi, Marathi, Nepali, Bengali, Assamese, Punjabi, Gujarati, Odia, Tamil, Telugu, Kannada, Malayalam, Sinhala, Thai, Lao, Khmer, Burmese, Arabic, Persian, Urdu, Pashto, Sorani Kurdish, Hebrew, Yiddish, Amharic, Tigrinya, Georgian, Armenian, Tibetan, Dhivehi, Syriac, Inuktitut, Cree, Cherokee, Tamazight, N'Ko, Fula, Adlam, Santali, Manipuri, Chakma, Rohingya, Nuosu Yi, Vai, Lisu, Javanese script, Balinese, Buginese.
- `andika`, `nunito`, `quicksand`, `literata`, `fraunces`, `patrick-hand`: Romanian, Croatian, Bosnian, Serbian Latin, Maltese, Vietnamese, Yoruba, Wolof.
- `andika`, `nunito`, `quicksand`, `literata`, `fraunces`: Azerbaijani, Igbo.
- `andika`, `nunito`, `literata`: Russian, Ukrainian, Belarusian, Bulgarian, Serbian Cyrillic, Macedonian, Kazakh, Kyrgyz, Mongolian.
- `literata`: Greek.
- `andika`: Hausa, Lingala, Twi.
- `andika`, `nunito`: Fula, Tajik.

Other scripts need no setting. The book font draws Latin letters, digits
and punctuation; Chinese (Simplified), Chinese (Traditional), Japanese, Korean, Arabic script, Hebrew, Devanagari, Bengali, Gurmukhi, Gujarati, Odia, Tamil, Telugu, Kannada, Malayalam, Sinhala, Thai, Lao, Khmer, Burmese, Georgian, Armenian, Ethiopic, Tibetan, Syriac, Thaana (Dhivehi), N'Ko, Adlam, Hanifi Rohingya, Tifinagh (Tamazight), Canadian syllabics (Inuktitut, Cree), Cherokee, Osage, Ol Chiki (Santali), Meetei Mayek (Manipuri), Chakma, Javanese script, Balinese, Sundanese script, Lontara (Buginese), Tai Tham, New Tai Lue, Tai Viet, Yi, Lisu, Vai and Bamum letters print in a matching Noto font, picked from
the letters (Chinese: Simplified unless the text has Traditional-only
characters; with kana it is Japanese). Right-to-left text (Arabic,
Hebrew, Persian, Urdu, Dhivehi, N'Ko, Adlam) is detected from its first letter: it runs right to
left and `align` "left"/"right" mean the start/end of the line (start =
right). Chinese and Japanese lines break between characters (never before
。、」 or small kana), Thai, Lao, Khmer and Burmese between words, Korean at
spaces. New text in tall scripts gets a larger `lineHeight` (up to 2).

## Ordering

A printed hardcover costs **€39 per copy + shipping** (VAT included).
Only a person pays; you do everything else.

1. `create_order` with `bookId` and `baseVersion` (the version the user
   approved). It runs the print check: `ready: false` + `issues` means fix
   those first. Later edits don't change an order.
2. Ask the user, one thing at a time, and pass it with `update_order`:
   their **email**, the **shipping address** (name, line1, city, postcode,
   country ISO-2, phone; the recipient can be someone else, e.g. a gift),
   then the **shipping speed** from `shippingOptions` (each with price and
   delivery estimate, the soonest to arrive first). `quantity` for more copies (up to 10; more than 10:
   the user emails support@papergarden.ai).
3. When `missing` is empty the order has `checkoutUrl`: the order page on
   papergarden.ai. Show the total (`price.display`) and give the link as
   a plain link, with no picture of the book. Stop there: the user checks the order there and presses Pay, which opens
   Stripe's payment page. The link is safe to forward (say, to a grandparent
   who pays); the `orderId` is not: it changes the order, so never show it.
   The link keeps working; if the order shows `draft` with nothing missing,
   call `update_order` with just the `orderId`.
4. `get_orders` shows status (paid → sent_to_printer → printing → shipped;
   or needs_attention, refunded), tracking and any `problem` (tell the user
   its message and fix). Once paid, an order shows its email and address
   only to the book's owner (the papergarden account it is saved in).
   `orderUrl` is the user's page to follow the order.
   To order another copy, `create_order` again.

**Where we ship:** 215 countries and territories, every one our
printer delivers to. Not to: Afghanistan (AF), Belarus (BY), Central African Republic (CF), Cuba (CU), Western Sahara (EH), Falkland Islands (FK), Equatorial Guinea (GQ), Guinea-Bissau (GW), Heard & McDonald Islands (HM), Iran (IR), Kiribati (KI), Comoros (KM), North Korea (KP), Myanmar (Burma) (MM), Nauru (NR), Niue (NU), St. Pierre & Miquelon (PM), Russia (RU), Solomon Islands (SB), Sudan (SD), St. Helena (SH), Sierra Leone (SL), Somalia (SO), South Sudan (SS), São Tomé & Príncipe (ST), Syria (SY), Tajikistan (TJ), Tokelau (TK), Turkmenistan (TM), Tuvalu (TV), Ukraine (UA), U.S. Outlying Islands (UM), Venezuela (VE), Yemen (YE).
Some countries need more in the address: `state` for
AE, AU, BR, CA, CN, CO, CR, ES, HN, ID, IN, IQ, IT, JM, JP, KN, KR, MX, PG, SV, TW, US (its ISO 3166-2 code
without the country part, or its name: "CA" or "California", "13" or
"Tokyo"); `taxId`, the recipient's tax ID, for Brazil (CPF / CNPJ), Chile (RUT), and Mexico (RFC), because customs there require it (if your `shippingAddress` has no
`taxId` field, give the user `orderUrl`: they enter the address with the
tax ID on the order page). Outside the EU, customs
duties or import taxes may be charged on delivery and the recipient pays
them: tell the user when the address is outside the EU.
Where the country has no postcodes (e.g. Hong Kong, the United Arab
Emirates, Qatar; 55 in all, listed in the `postcode` field), leave `postcode` out.

Address errors come back per field (`path: "shippingAddress.postcode"`)
with a `fix`: ask the user for exactly that. The printer also checks the
address: if it suggests a corrected one, the order has `addressSuggestion`
and `missing` contains `addressCheck`. Show both versions to the user and
call `update_order` with `acceptSuggestion: true` or `keepAddress: true`.
Until then the order is `draft`, with no `checkoutUrl`.

**The book changed after the order started?** The order then has
`bookChange` (what changed, when). Nothing moves by itself: unless
`bookChange.kept` is true, ask the user which to print, the book as it
is now or the version from when they ordered, and pass their choice with
`update_order` `printVersion: "current"` or `"ordered"`. Don't choose
for them. The payment page asks too until someone chooses.

## What the user wants to make

Once the user has said what they want to make, call `get_guide` with
`user_goal` (their words, any language) so the guide fits their book:
`https://papergarden.ai/api/v1/guide?user_goal=a%20photo%20album%20of%20our%20trip`.

## Connect

- **MCP** (Streamable HTTP, sign-in required): `https://papergarden.ai/mcp`
  - Codex: `codex mcp add papergarden --url https://papergarden.ai/mcp`
  - Claude Code: `claude mcp add --transport http papergarden https://papergarden.ai/mcp`
  - Without a token every request is HTTP 401 with
    `WWW-Authenticate: Bearer resource_metadata="https://papergarden.ai/.well-known/oauth-protected-resource"`:
    your client then signs the user in (OAuth 2.1, free account, email) and retries.
- **REST**: `https://papergarden.ai/api/v1`, OpenAPI at `https://papergarden.ai/api/v1/openapi.json`.
  JSON in, JSON out. Errors: HTTP status + `{"error": {"code", "message", "fix", "path", "retryable"}}`.
  `version_conflict` is 409, `invalid_input` is 422.
- **Sign-in**: required on MCP. On REST optional, except for `list_books`, `get_orders` without ids,
  `send_feedback`, and papergarden's own pictures: `generate_image`, `get_image_job`, `cancel_image_job`,
  `get_credits`. OAuth 2.1 authorization code + PKCE, `Authorization: Bearer <token>`. See
  `components.securitySchemes` in openapi.json and
  `https://papergarden.ai/.well-known/oauth-authorization-server/api/auth`.

Operations (identical over MCP and REST):

- `get_guide`: GET /api/v1/guide. How to make a papergarden book: workflow, story, pictures, layout, the cover, geometry and reference. Read topic "all" once before making a book. Once the user has said what they want to make, pass it as user_goal so the guide fits their book.
- `create_book`: POST /api/v1/books. Start a new picture book. Returns its bookId (also the edit key: keep it, don't show it in public links) and viewUrl (a read-only page to share). New books are anonymous.
- `show_book`: GET /api/v1/books/{bookId}/show. Open the book in the chat as an interactive widget (pages, print status and an Order button). Call it once after create_book so the user can watch; it refreshes itself when you edit. Other clients get the view link.
- `get_book`: GET /api/v1/books/{bookId}. The whole book (or some pages) as JSON: version, surfaces with layers, assets, print issues, printReady and the view link. Call it before editing if you don't know the current version.
- `view_book`: GET /api/v1/shared/{shareToken}. Read-only: the book behind a view link (/b/<shareToken>), with every surface's layers, print issues and printReady. Needs only the shareToken, never the bookId. No notes, no editing: nothing can change a book through its view link. Asked to edit a book from a link: say so, and offer to make a new book (or list_books for the user's own).
- `set_book`: POST /api/v1/books/{bookId}/edits/set_book. Change the book's title, its notes (your plan: manuscript, style, characters) or its paper colour. Replaces the old value. Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- `add_pages`: POST /api/v1/books/{bookId}/edits/add_pages. Add blank pages to a book, at the end or after a given page. Only adds pages; later pages get new numbers. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- `delete_pages`: POST /api/v1/books/{bookId}/edits/delete_pages. Remove pages from a book (never the whole book: papergarden can't delete books). Never use it to empty a book because the user asked to delete it. Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- `move_page`: POST /api/v1/books/{bookId}/edits/move_page. Move one page to another position in the book. If the page moves to the other side of the spread, full-page pictures are placed for that side. Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- `duplicate_page`: POST /api/v1/books/{bookId}/edits/duplicate_page. Copy a page with everything on it; the copy goes right after it. Only adds a page. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- `set_page`: POST /api/v1/books/{bookId}/edits/set_page. Give a page or the cover its own paper colour (null = follow the book colour again) and set your note for it (its picture plan: what the picture shows, the camera, the state line; not the page's words). Replaces the old value. Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- `add_layers`: POST /api/v1/books/{bookId}/edits/add_layers. Add layers to pages or the cover: text, a picture (an asset from add_image) or a shape. 1-100 in one call, e.g. the text of every page at once. Each is checked against the print rules. For a full-page picture use add_scenes. Only adds. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- `add_scenes`: POST /api/v1/books/{bookId}/edits/add_scenes. Put full-page pictures (scenes) on pages: 1-50 in one call. A full-page picture (a scene) on a page, placed by the server: edge to edge with bleed, centred on the part of the page the reader sees (shifted 18pt away from the spine, so the strip lost in the fold is the picture's own edge). It goes behind the other layers. If pages later move to the other side of the spread, the server mirrors the placement. Only adds: a page's earlier picture stays until you remove it with delete_layers. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- `update_layers`: POST /api/v1/books/{bookId}/edits/update_layers. Change existing layers: the words, position, size, font, colours, crop, mask and more. 1-100 changes in one call. Only the fields in set change; they replace the old values. Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- `delete_layers`: POST /api/v1/books/{bookId}/edits/delete_layers. Remove layers from pages or the cover, e.g. a picture you're replacing. 1-100 in one call. Never use it to empty a book because the user asked to delete it. Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- `move_layer`: POST /api/v1/books/{bookId}/edits/move_layer. Move a layer to the front or back (or a stack position), or to another page or the cover (same x, y). Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- `copy_layer`: POST /api/v1/books/{bookId}/edits/copy_layer. Copy a layer to a page or the cover, at the same or a new x, y. Only adds. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- `list_versions`: GET /api/v1/books/{bookId}/versions. The book's versions, newest first: what each edit changed and when. Look here for the version to bring back before calling restore_version (it replaces the whole book). Older ones: send before = the oldest version you have. Read-only.
- `restore_version`: POST /api/v1/books/{bookId}/edits/restore_version. Make the whole book look like an earlier version again (undo). It undoes every later change, also the user's own edits on the book page: find the version with list_versions. This makes a new version, so nothing is lost: the version before the restore can be restored too. Every version is kept: restore_version brings the old one back. Send baseVersion = the version you last saw. Returns the new version and the print issues on the pages it touched.
- `edit_book`: POST /api/v1/books/{bookId}/edits. Apply a batch of mixed ops to one book in one call: the same operations as the single edit tools (set_book, add_pages, add_layers, update_layers, ...), all or none, one new version. For agents that lay out many pages at once. A layerId in an op can also be a ref set by an earlier op in the same call. Send baseVersion = the version you last saw. Returns print issues for the surfaces you touched. Every version is kept: restore brings any of them back.
- `add_image`: POST /api/v1/books/{bookId}/assets. Turn a picture into a book asset (does not place it; place it with add_scenes or add_layers). Give exactly one source: url, image (a ChatGPT file), base64, uploadId (clients with a shell: create_upload_url), or assetId (a picture from the signed-in user's library, see list_images). PNG or JPEG (no WebP). Prefer transparent PNG cut-outs. The same picture twice gives the asset already there. Returns its size, transparency and URL.
- `generate_image`: POST /api/v1/books/{bookId}/image-jobs. Make a picture-book illustration with papergarden's image model, for assistants that can't make pictures themselves (if you can, make it yourself and use add_image). Needs the user's papergarden account and costs image credits (get_credits): 1 credit per picture, any size (a page, a spread or the cover). Credits are kept only for a picture actually delivered; a refused or failed picture costs nothing. Returns at once with a jobId; the picture takes about 30-120 s. Start every page's picture in a row, then call get_image_job with all the jobIds: it waits for them. Done pictures are already book assets: place them with add_scenes (full page) or add_layers. Sizes (width x height, multiples of 16, up to 4.2 megapixels): a page 1280x1280 (the default), a spread 2560x1280, a wraparound cover 2560x1392. No cut-outs (transparent pictures) yet. Picture-book illustrations only: no photographs or photorealism, nothing sexual, no gore.
- `get_image_job`: POST /api/v1/image-jobs/check. How the pictures started with generate_image are doing. Waits up to waitSeconds (default 30, at most 45) and answers as soon as one of them is done, so call it again and again until allFinished; no sleep needed in between. Done: the picture is a book asset (place it with add_scenes or add_layers) and a small preview is attached to look at. Failed or cancelled: error.fix says what to do; its image credits went back. Without jobIds: the user's newest 20 (of bookId, if given).
- `cancel_image_job`: POST /api/v1/image-jobs/{jobId}/cancel. Stop a picture that is still being made (generate_image); its image credits go back. A finished picture stays (it is an asset of the book).
- `get_credits`: GET /api/v1/credits. The signed-in user's image credits for generate_image, what a picture costs, the packs for sale and buyUrl: the papergarden.ai page where the user buys more (only the user pays; never open it for them).
- `create_upload_url`: POST /api/v1/books/{bookId}/uploads. One-time upload links for a book. With a shell or HTTP client (Codex, Claude Code): PUT local image files to uploadUrl; with ?label=... each file becomes a book asset right away (no add_image call needed). Ask for all the links you need at once with count. For photos only the user has (one they showed you that you can't pass to add_image, e.g. in Claude.ai): give them pageUrl, where they add 1-3 photos of one person, pet or thing; get_book then lists them.
- `render`: POST /api/v1/books/{bookId}/renders. A picture (JPEG) of pages, a spread or the whole book as a contact sheet, as the reader will see it: pages trimmed, the fold shaded on the spine side, the cover with its wrap folded away. Use it to judge your layout like an art director. guides: true shows the whole print sheet instead, with trim (red), safe area (green), the fold band next to the spine (amber) and the cover wrap (shaded).
- `create_order`: POST /api/v1/orders. Start an order for the book as it is at baseVersion (frozen: later edits don't change it). Runs the print check first. Give email, shippingAddress and shippingLevel now or later with update_order. When nothing is missing, the order has a checkoutUrl: give it to the user to pay (only a person pays). A book has at most one unpaid order: calling this again reuses it as it is; if the book changed since, it has bookChange (ask the user which version to print). €39 per copy + shipping.
- `update_order`: PATCH /api/v1/orders/{orderId}. Set or change quantity, email, shippingAddress (returns live shippingOptions with prices) or shippingLevel on an unpaid order. When nothing is missing, the order gets a checkoutUrl for the user to pay. When the order has bookChange, printVersion records the user's choice of version. Same input twice gives the same order.
- `get_orders`: GET /api/v1/orders. One order (orderId) or all orders of a book (bookId): status, price, payment link, tracking, problems. Read-only.
- `list_books`: GET /api/v1/books. The signed-in user's books across chats (needs the papergarden account connected). Anonymous books appear here once the user claims them. include ["cover"] adds each cover.
- `list_images`: GET /api/v1/images. The signed-in user's picture library: every picture made for their books (character sheets, the family dog, a favourite toy), newest first, up to 500. Use one in another book with add_image's assetId instead of drawing it again. Needs the user's account. Read-only.
- `send_feedback`: POST /api/v1/feedback. Send the papergarden team a problem report or a feature idea, in the user's words. Use it only when the user asks to report a bug or request a feature (or agrees when you offer it), and never without their say-so: show them what you will send first. Write the message from what the user said (what they did, what happened, what they expected); add no personal data they didn't write themselves (no names, addresses or emails). Add bookId or orderId if it's about one of their books or orders. contact: true only if the user agrees to be emailed back about it. Needs the user's papergarden account. Only adds: changes no book or order.

REST example:

```sh
curl -s -X POST https://papergarden.ai/api/v1/books -H 'content-type: application/json' -d '{"title":"Mila and the Rain"}'
curl -s -X POST https://papergarden.ai/api/v1/books/<bookId>/uploads -H 'content-type: application/json' -d '{"count":2}'   # → uploads[].uploadUrl (and pageUrl: a page where a person adds photos)
curl -s -X PUT --data-binary @mila.png -H 'content-type: image/png' "<uploadUrl>?label=Mila"             # → the new asset
curl -s -X POST https://papergarden.ai/api/v1/books/<bookId>/edits -H 'content-type: application/json' -d '{"baseVersion":1,"ops":[...]}'
# papergarden draws (signed in, image credits): start, then wait for it
curl -s -X POST https://papergarden.ai/api/v1/books/<bookId>/image-jobs -H "authorization: Bearer $TOKEN" -H 'content-type: application/json' -d '{"label":"Mila jumping","prompt":"..."}'   # → jobId
curl -s -X POST https://papergarden.ai/api/v1/image-jobs/check -H "authorization: Bearer $TOKEN" -H 'content-type: application/json' -d '{"jobIds":["<jobId>"],"waitSeconds":45}'   # → jobs[].asset when done
```

## Help and guides (for people)

- [Help & guides: every guide and the questions parents ask](https://papergarden.ai/help)
- [How to make a children's book (with AI, from idea to hardcover)](https://papergarden.ai/guides/how-to-make-a-childrens-book)
- [How to make a children's book with ChatGPT and print it](https://papergarden.ai/guides/childrens-book-with-chatgpt)
- [How to make a children's book with Claude and print it](https://papergarden.ai/guides/childrens-book-with-claude)
- [Make a children's book in any AI assistant (MCP)](https://papergarden.ai/guides/any-ai-assistant)
- [Children's book printing: how to print a book you made with AI](https://papergarden.ai/guides/childrens-book-printing)
- [Personalized children's book: make one that looks like your child](https://papergarden.ai/guides/personalized-childrens-book)
- [Personalized birthday book, and books for other moments](https://papergarden.ai/guides/personalized-birthday-book)
- [How to illustrate a children's book with AI](https://papergarden.ai/guides/illustrate-a-childrens-book-with-ai)
