## Getting started

### Quickstart

On one machine you need no `.env`. Clone Socia beside [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia),
which runs its database, models, and sign-in, then start both:

```sh
git clone https://github.com/pranjallk1995/Luna_Sentia.git
git clone https://github.com/pranjallk1995/Luna_Socia.git
./Luna_Sentia/luna.sh start socia
```

`start` pulls the release images, starts Sentia and waits until it is healthy, then starts
Socia. Once both are up, it deletes the images their new ones replaced. The first start also
downloads the chat, vision and image models, which takes a while. Open
<http://localhost:18503> and sign in as Sentia's owner with one click, then choose a
girlfriend, or create one. To run your local code instead, use
`./Luna_Sentia/luna.sh start --build socia`. Every option of `luna.sh` is in
[Start everything](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#start-everything).

<p align="center">
  <a href="https://github.com/pranjallk1995/Luna_Sentia/blob/main/assets/luna-sh-demo.mp4"><img src="https://raw.githubusercontent.com/pranjallk1995/Luna_Sentia/main/assets/luna-sh-demo.webp" alt="A terminal running luna.sh: starting Sentia and every app, showing one app's containers, stopping and starting Lumia alone, listing every app's containers, then watching Lumia while a saved file syncs and restarts its UI" width="900"></a>
</p>

<p align="center"><em>Start everything, check one app, stop and start it alone, list every app, then
develop with <code>--watch</code>. Select it for the sharper video.</em></p>

### Settings and a public address

Sentia's defaults pull `huihui_ai/qwen3-abliterated:8b`, `huihui_ai/qwen3-vl-abliterated:8b-instruct`
and the image model, and create the `lunasocia` role and database with the password
`lunasocia-dev`, which is Socia's default too. Socia uses the GPU for her voice and face
recognition (`gpus: all`), like Sentia's Ollama.

With a tunnel, copy `.env.example` to `.env`, set `UI_PUBLIC_URL`, and route that address to
`127.0.0.1:18503`, under `SENTIA_AUTH_COOKIE_DOMAIN`, so the sign-in cookie reaches it. Every
setting is described in `.env.example`.

### Releases

Each release is on the [Releases page](https://github.com/pranjallk1995/Luna_Socia/releases), with what changed and how to
upgrade. The `docker-compose.yaml` on `main` names the images of the latest release, so
`git pull`, then `./Luna_Sentia/luna.sh start`, updates to it. When a release needs a newer
Luna Sentia, its notes say so: upgrade Sentia first. The release of every Luna app is
listed in [Luna Sentia's Releases](https://github.com/pranjallk1995/Luna_Sentia#releases).
