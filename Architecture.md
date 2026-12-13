## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Socia/raw/main/docs/luna-ecosystem.svg)

<!-- luna-models:start -->
**Which app uses which model.** All of them run on Luna Sentia, which keeps Socia's chat model on the GPU and lets the others visit; see its [Models](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#models) and [Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model).

| Model | Served by | Used by | Before changing it |
| --- | --- | --- | --- |
| `huihui_ai/qwen3-vl-abliterated:8b-instruct` (Qwen3-VL 8B, uncensored) | Ollama, at 16k context for every app; in Socia's chat model's place while Luna looks at a photo | Lexia (`DOCUMENT_MODEL`), Visia (`VISION_MODEL`), Vibia (`CAPTION_MODEL`), Fiora (`OLLAMA_MODEL`), Socia's photo replies (`LUNASOCIA_VISION_MODEL`) | `model_checks/check_model.py`, then Lexia's, Visia's and Vibia's `model_evaluations/` and Socia's cat game |
| `huihui_ai/qwen3-abliterated:8b` (Qwen3 8B, uncensored) | Ollama, resident at `SENTIA_RESIDENT_CONTEXT` | Socia's chat (`LUNASOCIA_CHAT_MODEL`) | `model_checks/check_model.py --context 8192`, then Socia's `model_evaluations/` |
| `qwen3-embedding:0.6b` (Qwen3-Embedding 0.6B) | Ollama, resident beside Socia's chat model (1 GB, at 4k) | Lexia's semantic search and Scientia's search (`EMBEDDING_MODEL` in each); what Socia remembers by herself, and the lines of her memory a message is about (`LUNASOCIA_EMBED_MODEL`) | Re-embed with Lexia's `reindex_semantic_search`; train Socia's neurons again (her notebook 03, Part B) |
| Qwen-Image 2.1 Turbo (4-bit text encoder, int8 diffusion model) | Sentia's imagegen (diffusers), GPU, one picture at a time | Socia's pictures of Luna; pictures drawn on request in Vita (food), Vibia (covers), Visia (new images) and Scientia (entries) | A few pictures by hand |
| SigLIP 2 (`google/siglip2-base-patch16-224`) | Visia itself, GPU only | Visia's meaning search | Pinned in Visia's image; `backfill_metadata` re-embeds |
| CLAP (`laion/clap-htsat-unfused`) | Vibia itself, GPU or CPU | Vibia's listening and search | Pinned in Vibia's image; every track is heard again |
| Docling (layout, tables, OCR) | Lexia itself, GPU or CPU | Lexia's page reading | Pinned in Lexia's image |
| Whisper `large-v3-turbo`, Kokoro 82M | Socia itself, GPU (about 1.5 GB, and 0.2 GB for CUDA, loaded at start) or CPU | Socia's voice messages and Luna's voice (`LUNASOCIA_STT_MODEL`, `LUNASOCIA_TTS_VOICE`, `LUNASOCIA_VOICE_DEVICE`) | Listen to a few replies; downloaded on first use |
| InsightFace `buffalo_l` (SCRFD, ArcFace) | Socia itself, GPU (about 0.4 GB, loaded with the vision model for a photo) or CPU | Whose faces are in a photo, Luna's or the owner's, told to her vision model | Socia's `model_evaluations/self_recognition.py`; non-commercial licence |
<!-- luna-models:end -->

Every Luna app but Luna Socia is a React UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`; Socia, the owner's chat with Luna, is one service with no MCP
server of its own. Each app's data lives in Sentia's PostgreSQL (Lexia's documents and their extracted details in
Sentia's Neo4j graph), people sign in through Sentia's
`auth`, and model calls go through Sentia's model monitor, which times each one, samples
the GPU and keeps Socia's chat model resident, to its Ollama. Socia's pictures come from
Sentia's image service (Qwen-Image 2.1 with diffusers), which takes turns with Ollama on the GPU. Visia's SigLIP 2, Vibia's CLAP
and Lexia's Docling run inside those apps instead, each in a process that exits when idle.
Orange lines are Visia image URLs that other apps use: food images for Vita, room images
for Lumia, and cover art for Vibia. The rose line is lab reports: Vita reads the health reports Lexia stores,
with their results and PDFs, for its Health reports page. Grey dashed lines are planned: links into Fiora (tax
details from Lexia, transaction image and icon URLs from Visia). Luna Unia is the one home
for the other apps, on port 42069: it checks which Luna stacks are running and opens each
one with the shared sign-in. Luna Scientia keeps
chapters of AI conversations: a LangGraph workflow asks the assistant for each part over MCP, and
Sentia's embedding model makes them searchable by meaning. The purple line is the mood and beats of the track Vibia
plays, which Lumia's lights follow. The green line is Socia using the other apps' MCP tools (Scientia's not yet)
and Sentia's, as the owner: it signs in to them with OAuth like any MCP client, so Luna can
play music, dim the lights or find a photo from the chat.

| Component | Technology | Purpose |
| --- | --- | --- |
| Page and API (`luna-socia-ui`, `:18503`) | Starlette, plain HTML, CSS and JavaScript | The chat, her settings, "You", and the Luna apps; for the owner only |
| Chat and photos | Sentia's Ollama, through its model monitor | Her replies (`LUNASOCIA_CHAT_MODEL`, resident) and what she sees (`LUNASOCIA_VISION_MODEL`) |
| Pictures | Sentia's image service, Qwen-Image 2.1 Turbo with diffusers | Pictures of her, her face from her profile picture |
| Voice and faces | faster-whisper, Kokoro, InsightFace on ONNX Runtime, in Socia | Voice messages, her voice, whose faces are in a photo |
| Her phone | MCP client of every Luna app and of Sentia | Using your Luna apps for you |
| Storage | Sentia's PostgreSQL (`lunasocia`) and the `luna_socia_data` volume | Girlfriends, chats, memory; pictures, photos and models |

### How a turn works

1. What you send is stored in the `lunasocia` database, in its chat: your first message in a
   new chat starts it and names it.
2. Her reply streams from the chat model, with her persona ([`ui/app/persona.py`](https://github.com/pranjallk1995/Luna_Socia/blob/main/ui/app/persona.py)), what she
   remembers about you (its core lines, and the details your message is about: `ui/app/recall.py`),
   and the last 20 messages of this chat. Her own
   looks, described once from her profile picture, are part of it.
   - **With a photo**, or a question about one from the last 4 messages ("which one is
     better?", "what did I circle?"), the vision model answers instead. It sees the chat's last
     3 photos and pictures, and the last 16 messages; not her profile picture, which it took
     for one of yours. Under each picture, face recognition says whose faces are in it: hers, yours
     (from your picture and "Photos of you", at the top right), or someone else's. The vision model goes
     by that rather than by how a face looks: on its own it took 23 of 24 women drawn to look
     like her for herself, and with it none. It then describes your photo once, and her later replies, from the chat model,
     read that description in brackets. Right after, Socia swaps the chat model back onto the
     GPU in the background, so your next message does not wait for it.
3. When a picture fits (you ask for a selfie, a picture of the two of you, or for her to step into your
   photo from this chat), she calls her `create_image` tool. Socia sends Sentia's image service the
   prompt (`ui/app/images.py`) with 3 of her pictures as references and, if asked, one of your pictures
   ("selfie together", "add me", "us": drawn like hers, from your picture and "Photos of you") or your
   last photo. Her voice models leave the GPU for it. The service unloads every Ollama model, reads
   the prompt in one process and draws in another, each giving the GPU back when it exits; then the
   monitor loads her chat model back, and her voice returns. About 1.5–4 minutes.

4. When you ask for something one of your Luna apps does, she uses it first: see below.

Measured on an RTX 5070 (12 GB): a reply starts in about 0.3 s, and is written in about 1 s,
once the chat model is loaded; a reply to a photo takes about 15–20 s, most of it loading
the vision model in the chat model's place, and the chat model is back about 4 s later; a
picture takes about 40 s; her voice about 0.2 s per reply; a 30-second voice message about
3 s to transcribe. At rest, her chat model and voice use about 8 GB of the GPU, and about
10.5 GB while she looks at a photo.

### Models

| Part | Model | Where it runs | Before changing it |
| --- | --- | --- | --- |
| Chat | `LUNASOCIA_CHAT_MODEL` (default `huihui_ai/qwen3-abliterated:8b`, an uncensored Qwen3 8B, about 5.2 GB with 8k context), resident on the GPU | Sentia's Ollama, through its monitor, on the GPU | Compare it with [`model_evaluations/`](https://github.com/pranjallk1995/Luna_Socia/blob/main/model_evaluations/README.md) and check it fits with Sentia's `model_checks/check_model.py --context 8192` |
| Photos sent to Luna | `LUNASOCIA_VISION_MODEL` (default `huihui_ai/qwen3-vl-abliterated:8b-instruct`, an uncensored Qwen3-VL 8B, about 6.1 GB with 16k context, the model every Luna app shares) sees them and answers as her, then describes each photo for her later replies (`LUNASOCIA_VISION_CONTEXT_TOKENS`, default 16384, the context the other apps ask for, so Ollama does not reload it). It takes the chat model's place on the GPU for that reply | Sentia's Ollama, on the GPU | Socia's cat game (`model_evaluations/`), then a few photos by hand |
| Faces in photos | InsightFace `buffalo_l` (SCRFD finds faces, ArcFace makes a face print of each), compared with her profile picture and other pictures, and with your photos in "Photos of you" (similar enough at `FACE_MATCH` 0.55). Paired with the vision model: it tells it whose faces are in each picture | Here, on the GPU (about 0.4 GB, 50 ms a photo): they load with the vision model for a photo and leave with it. Downloaded once to the data volume | `model_evaluations/self_recognition.py` |
| Pictures of Luna | Qwen-Image 2.1 Turbo, 8 steps; 3 of her pictures (her profile picture and up to 6 others) are the face references, drawn at random: those used lately less often, and a little more often those in pictures you liked (❤️ 😘 🔥 👍), so her poses vary | Sentia's image service (diffusers), on the GPU | A few pictures by hand |
| Voice messages | faster-whisper `LUNASOCIA_STT_MODEL` (default `large-v3-turbo`, int8/float16) | Here, on the GPU (`LUNASOCIA_VOICE_DEVICE`, default `cuda`; `cpu` to keep it off the GPU), loaded at start | A few voice messages by hand |
| Her voice | Kokoro 82M, in the voice chosen for her (16 female English and Hindi voices; `LUNASOCIA_TTS_VOICE`, default `af_heart`, for new girlfriends) | Here, on the GPU with Whisper (about 1.5 GB for both, and 0.2 GB for CUDA), loaded at start. Socia measures what each model takes as it loads and reports it to Sentia's monitor | Listen to a few replies |
| Her memory | The chat model reads imported ChatGPT or Claude chats for facts about you, in the background; reading her own chats too is off until it is reliable (`LUNASOCIA_READ_CHATS=1`) | Sentia's Ollama, on the GPU, only while no reply is being written | `model_evaluations/remember.py`, then import a small export and read what she remembers |
| What she remembers by herself | Qwen3-Embedding 0.6B (`LUNASOCIA_EMBED_MODEL`, default `qwen3-embedding:0.6b`, the one Lexia's search uses) embeds your message and her reply, each with the line before it, and two small neurons decide whether either holds a lasting fact. The chat model then writes it in one line (`LUNASOCIA_REMEMBER_AUTO`, default on). The same model finds the lines of her memory your message is about | Sentia's Ollama, resident on the GPU beside her chat model (1 GB, at 4k context: `SENTIA_RESIDENT_MODEL`) | Notebook 03, Part B: the neurons are trained on its embeddings, so train them again |

#### The models in Socia itself

Her voice, both ways, and face recognition run inside Socia rather than in Sentia's Ollama.
Whisper and Kokoro load when Socia starts and stay (about 1.5 GB of the GPU, and 0.2 GB for
CUDA); the face models load beside the vision model for a photo and leave with it. Socia
measures what each one takes as it loads and reports it at `GET /api/models`, so Sentia's
model monitor shows them beside Ollama's. Set `LUNASOCIA_VOICE_DEVICE=cpu` to keep them off
the GPU. The face models' weights are for non-commercial use only.

## Data model

### Database diagram

The `lunasocia` database's tables (`public` schema: Socia is the owner's alone), drawn from the live database. Lines are foreign keys; `PK` marks primary keys, `FK` foreign keys, `UK` unique columns.

```mermaid
erDiagram
    apps_connection {
        bool singleton PK
        text client_id
        text client_secret
        text redirect_uri
        text access_token
        text refresh_token
        float8 access_expires
        timestamptz connected_at
    }
    chats {
        int8 id PK
        text title
        timestamptz created_at
        timestamptz updated_at
        int8 companion_id FK
        text named
        text notes
        int8 remembered_to
    }
    companions {
        int8 id PK
        text name
        jsonb persona
        text voice
        text memory
        timestamptz created_at
        timestamptz updated_at
    }
    images {
        int8 id PK
        text kind
        text file
        text prompt
        timestamptz created_at
        int8 chat_id FK
        text visia_hidden
        text lexia_hidden
    }
    documents {
        int8 id PK
        int8 chat_id FK
        text file
        text title
        int4 pages
        text text
        text lexia_hidden
        timestamptz created_at
    }
    memory_lines {
        int8 companion_id PK, FK
        text line PK
        text kind
        bytea vector
        timestamptz_array recalls
        text embedded_by
    }
    memory_sources {
        int8 id PK
        int8 companion_id FK, UK
        text source UK
        text external_id UK
        text title
        jsonb messages
        timestamptz started_at
        text facts
        bool merged
        timestamptz created_at
    }
    messages {
        int8 id PK
        text role
        text content
        int8 image_id FK
        text photo_note
        timestamptz created_at
        int8 chat_id FK
        text reaction
        jsonb apps
        timestamptz edited_at
        jsonb remembered
        int8 reply_to FK
        int8 document_id FK
    }
    owner_profile {
        bool singleton PK
        text name
        text about
        timestamptz updated_at
    }
    picture_references {
        int8 companion_id FK
        text reference
        int8 image_id FK
        timestamptz used_at
    }
    chats ||--o{ images : "chat_id"
    chats ||--o{ messages : "chat_id"
    images ||--o{ messages : "image_id"
    messages |o--o{ messages : "reply_to"
    chats ||--o{ documents : "chat_id"
    documents ||--o{ messages : "document_id"
    companions ||--o{ memory_lines : "companion_id"
    images ||--o{ picture_references : "image_id"
    companions ||--o{ picture_references : "companion_id"
    companions ||--o{ chats : "companion_id"
    companions ||--o{ memory_sources : "companion_id"
```

The `luna_socia_data` volume holds each girlfriend's profile picture and avatar crop
(`/data/companions/<id>`) and her other pictures (`/data/companions/<id>/references`, added
and removed in her settings), the owner's picture and photos of themselves (`/data/owner`, from
"You" at the top right), the pictures and photos of the chats (`/data/images`), and the
voice and face models, downloaded the first time they are used (`/data/models`), with CUDA's kernels
for this GPU (`/data/models/cuda-cache`): the first start compiles them, in about 30 s.

The database keeps each girlfriend (`companions`: persona, voice, memory), her chats (`chats`,
with their `messages` and `images`), and the conversations imported into her memory
(`memory_sources`), each memory line's kind, embedding and reads (`memory_lines`), the owner's name and details (`owner_profile`), and its sign-in to your Luna apps (`apps_connection`). Every chat is kept, so her long-term memory can draw on all of them. On a
desktop, her chats are listed beside the conversation, and on a wide screen her profile is on
the other side; on a phone, open the list from the menu button at the top left. Start a new
chat with the pencil, and rename or delete a chat from the list. Deleting a chat removes its
messages and pictures; deleting a girlfriend (from "Edit her") removes her chats, pictures
and memory.
