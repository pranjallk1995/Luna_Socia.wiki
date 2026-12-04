## Luna Socia

> Luna Socia is a local-first, private chat with the AI girlfriends you create: text, voice
> messages, photos, and pictures of her. Everything runs on your own machine, for the owner only.

You create each girlfriend: her name, her face, how she texts, her voice, and what she
remembers about you. She answers by text and, if you like, aloud; she looks at the photos you
send and knows whose faces are in them; she takes pictures of herself, or steps into yours;
and she can use your other Luna apps for you, from playing a song to dimming the lights.
Socia is one service (`ui`): the page and its API, behind Luna's single sign-on.

> **Requires Luna Sentia, running and healthy:** Socia's chat, vision and image models
> run in [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia), and its data is in
> Sentia's PostgreSQL. Start Sentia first, as described under [Getting started](https://github.com/pranjallk1995/Luna_Socia/wiki/Getting-Started).

### Who can use it

Only the owner: Socia's page and API refuse everyone else, and Luna Unia shows its card to
the owner only. Its models run on the home's one GPU, and she can act in every Luna app as you.

## Girlfriends

Create one from the card on the landing page, and change her later with "Edit her":

- **Who she is:** her name, and anything you write about her (age, work, what she loves,
  how you met), which goes into her persona.
- **Her picture:** crop her avatar and add up to 6 more pictures of her, in different poses,
  from her chat's settings; with her profile picture, they show her face. Each picture of her takes 3 of them at random,
  her profile picture like any other, so no one picture sets her face and look: each use raises
  a picture's score, which wears off with time, and the higher it is the less likely it is drawn;
  ones in pictures you react to with ❤️ 😘 🔥 or 👍 come back a little sooner.
- **How she texts:** one of five styles (playful, sweet, sassy, shy, calm), reply length,
  how many emoji, and her language (yours, English, Hinglish, or Hindi in Devanagari).
- **Her voice:** one of Kokoro's English and Hindi voices, each with a sample to play.
  Messages in Devanagari are spoken with the Hindi phonemizer.

Luna, from before there could be several, becomes the first girlfriend when Socia starts:
her chats move to her, and her files to `/data/companions/<id>`.

### You

Your picture at the top right, on every page, opens what every girlfriend knows about you:

- **Your picture** and **what she calls you** (your sign-in's first name until you choose one).
- **About you:** your age, work, what you love; every girlfriend reads it before she replies.
- **Photos of you:** up to 5, so she knows you in the photos you send, with your picture too. A
  picture of the two of you takes one of them at random, the ones used lately less often; their
  clothes and setting can carry over, so plain, well-lit photos of your face work best.
  Each must show a face; one face a photo, straight on and turned a little, works best.

### Her memory

Upload the export ChatGPT or Claude emails you (the .zip, or the `conversations.json` inside
it) in "Edit her". Socia keeps every conversation in `memory_sources`, then the chat model reads
your own messages in each one (not the assistant's) for lasting facts, about 2 s a conversation,
and merges them into a short list (up to 4,800 characters). Reading
pauses while she answers you; the form shows its progress, and you can edit what she
remembers. Importing the same export again skips the conversations she already has.

Reading her chats in Socia the same way is built but off (`LUNASOCIA_READ_CHATS=1` turns it
on): on real chats it still took what photos showed for facts about you.
`model_evaluations/remember.py` checks what she would remember before it is turned on.

**She also remembers by herself.** After each text reply (not a photo turn), Socia reads your
message and her reply, each with the line before it, through a small embedding model (Ollama's
`qwen3-embedding:0.6b`, the one Lexia's search uses). Two neurons
decide whether your message holds a lasting fact about you, or her reply something new about
herself. Only then does her chat model write the fact, as one short line from those words.

**A fact she knows isn't saved twice, however it is worded.** Every way she remembers goes through
the same check: what she learns by herself, what her `remember` tool saves, and what she reads from
her quiet chats and imported conversations, into her memory or her bio.
- **Near copies:** the embedding model compares the fact with each line she has (and with the facts
  learnt beside it); a near copy (cosine 0.95 or more) is skipped at once.
- **Close, but maybe not the same:** for lines merely close to it (0.65 or more, the closest three),
  her chat model is asked whether they state the same fact. "Their cat is called Mini" and "Their job
  is nursing" are skipped beside "They have a cat named Mini" and "They work as a nurse", while "They
  have a dog named Mini" and "Their favourite food is biryani" are kept beside the cat and pizza.
  Closeness alone would get both kinds wrong.
- **When a model is away:** without the chat model, closeness of 0.8 decides; without the embedding
  model, the fact is kept rather than lost.
- **Where it goes:** a fact about you goes into what she remembers, and one about herself into her
  bio.
- **Corrections:** when a new fact makes a line no longer true (a new name for the same pet, a move,
  a new job, a changed date), her chat model is asked, and the fact replaces that line in its place.
  Facts that can both be true (a second pet, another favourite) are added. Without her chat model
  nothing is replaced. She can also forget a line you ask her to, found by its words or by meaning.
  Only her memory of you is corrected; her bio only grows.
- **What you see:** "Remembered:" under her reply, or what she replaced or forgot.
- **What's stored:** only that one line. Your chat text never is.
- **What it skips:** the neurons speak only when fairly sure. Something she misses, you can remind
  her of, and her `remember` tool still saves what you ask her to remember.
- **The neurons:** Socia ships with neurons trained on written examples. Train your own in
  [notebook 03](https://github.com/pranjallk1995/Luna_Socia/blob/main/notebooks/03_remember_training.py) (Part B), on your chats too, and copy its
  `neurons.npz` to `/data/remember/neurons.npz`; Socia then uses yours.
- **Turning it off:** `LUNASOCIA_REMEMBER_AUTO=0` leaves it to her tool alone.

**What she reads for a reply.** Her whole memory in every reply made her bring it up in small talk,
so each line is sorted once by her chat model, after a turn (`ui/app/recall.py`, from
[notebook 04](https://github.com/pranjallk1995/Luna_Socia/blob/main/notebooks/04_memory_recall.py)):
- **Core** (who you are: family, pets, home, work, health, dates, how you met): always read.
- **Detail** (a like, a habit, a plan): read only when your message is about it. The embedding
  model compares your message with each detail, and up to 6 that are at least 0.5 alike come in.
  "lol" or "good morning" bring up none.
- **Junk** (not a lasting fact, such as "Their message was..."): never read.
- A line not sorted yet is read as core. All she reads stays within 500 tokens.

**What she forgets.** Each time a detail is read it grows stronger, and it weakens with time
(ACT-R's base-level activation: the log of the sum of each read's age in days to the power
-0.5). Past 60 details, junk goes first, then the weakest. Core lines are never forgotten. What
you see and edit in "Edit her" is still her whole memory.

**Refresh**, beside what she remembers in "Edit her", loads the facts saved in chats since you
opened it. Notebook 03 also has a LoRA fine-tune of her chat model, the other way it tries.

Her persona and memory are prompt-only for now: a separate model per girlfriend would not fit
on the GPU beside the resident chat model. The imported conversations stay in the database as
the training data for her fine-tuned model later.

### In the chat

Send text, a voice message (the microphone), or up to 3 photos at once: choose them with the
photo button, or paste one with Ctrl+V. A photo shows straight away with how much of it has
uploaded. On a desktop, the smiley beside it opens an emoji picker. React to a message with an
emoji, or double-tap hers for a heart; she reacts to yours too. Each of her replies can be
read aloud, and any picture downloaded. The pencil beside your message changes its words, marked
"edited"; she reads the new words from her next reply on. The × beside a fact under
"Remembered:" takes it out of her memory or bio.

**Rich text**, in your messages and hers:

| Type | Shows | Keys (Ctrl, or ⌘) |
| --- | --- | --- |
| `**words**` or `__words__` | **words** | Ctrl+B |
| `*words*` or `_words_` | *words* | Ctrl+I |
| `~~words~~` | ~~words~~ | Ctrl+Shift+X |
| `` `words` ``, or three backticks around a block | `words` | Ctrl+E |
| `[words](https://example.com)`, or a bare address | a link | |

The **Aa** button has the same formatting, for phones. With words selected, the marks go around
them, or come off.

**Reply** to any message, hers or yours: the arrow under it, or pull it to the right on a phone.
It shows above the message box with its words and picture (× or Esc drops it), then above your
message as a quote. Tap the quote to go back to that message, which lights up, with earlier
messages loaded if it is far back. She reads what you replied to, and what its photo or picture
showed, before your words.

The **lock** beside a picture's download button keeps it among your hidden images in
[Luna Visia](https://github.com/pranjallk1995/Luna_Visia), behind your hidden-items PIN: never in
the gallery, its searches, or any app's tools. It is tagged `luna socia` and her name (or
`photo`), and the lock shows a tick once it is kept. Visia's route for this only takes pictures in,
so Socia can never read your hidden images back. It needs Luna Visia 2.1.0 or later and
`LUNAVISIA_COMPANION_TOKEN` in `.env`, the same value as in `Luna_Visia/.env`.

You can also just ask her ("save this in Visia"): her `save_picture` tool saves the chat's
latest pictures (up to 3) among your hidden images, and only in your visible gallery when you
say so ("in my gallery", "not hidden"). If you plainly ask and she only says she did, it is
saved anyway.

**Documents.** The photo button takes PDFs too (up to 3 at once, with photos, or pasted). A PDF shows as
a card that opens it, and she reads its text, so she can talk about a statement or a report; a
scanned PDF with no text she knows only by name. The lock on the card, or asking her ("save this in
Lexia"), keeps it among your hidden documents in [Luna Lexia](https://github.com/pranjallk1995/Luna_Lexia),
which reads and files it; a photo of a bill or an ID can go the same way. It goes into your visible
library only when you say so ("in my library", "not hidden"). Lexia does not take the same document
twice, even downloaded again with other bytes, and its route only takes documents in. This needs
`LUNALEXIA_COMPANION_TOKEN`, the same value in `.env` here and in `Luna_Lexia/.env`, and Luna Lexia 2.5.0
or later.

When your computer has more than one speaker, choose the one her voice plays on under
"Speaker" in the chat's settings (Chrome and Edge; other browsers use the default). The browser
names its speakers once Socia may use the microphone, so "Find speakers" asks for it first. The
choice is kept in that browser; if that speaker is not connected, she plays on the default.

## Her phone: your Luna apps

Luna can use your other Luna apps for you: play a song on the speakers (Vibia), dim the
lights (Lumia), find a photo (Visia), tell you what you ate (Vita) or spent (Fiora), look
up a document (Lexia), or say how busy the GPU is (Sentia). Choose **Connect Luna apps** on
the home page, or in a chat's settings menu, and allow Luna Socia on Sentia's sign-in page,
once. The home page's button then shows how many apps are running, and the settings menu
lists every app as running, not running or not connected; disconnect from either. Each
reply in which she used an app shows which, under it, such as "🎵 Luna Vibia · play_tracks",
kept with the message (`messages.apps`).

- **How it signs in.** Socia registers itself with Sentia's `auth` as an OAuth client and
  asks for one token that names no particular app, so every Luna MCP server accepts it, as
  the owner, like a connector in Claude. The sign-in uses PKCE. Access tokens last an hour,
  and Socia refreshes them itself; each refresh token works once. They are kept in the
  `apps_connection` table. If Sentia stops accepting them, Socia disconnects until you
  connect again.
- **How she uses them.** Her context is 8k tokens, too small for every app's tools. Before
  she answers, the chat model is asked whether your message needs one of the running apps,
  and if so which of its tools (at most three); those she gets as her own functions, such as
  `visia__search_images`, with a line telling her to call one now. She also always has
  three general ones: `app_tools` lists what one app can do, `app_tool_help` shows a tool's
  arguments, and `use_app` runs it. A tool call she writes out as text instead of making it
  is made for her and never shown. She may take up to five rounds before she replies, and
  the page shows "using Luna Vibia…" meanwhile. Each answer she reads is cut to 2,400
  characters.
- **Where.** Socia calls each server on `luna_sentia_network` (`ui/app/apps.py`): Fiora,
  Lexia, Lumia, Vibia, Visia and Vita at `luna-<app>-mcp:8000/mcp`, and Sentia's at
  `luna-sentia-monitor:8001/mcp`. An app that is not running is left out.
- She acts as you, with everything your connectors can do, including deleting. She uses an
  app only when you ask for something it does.
