## Development

### Changing a model

Before changing `LUNASOCIA_CHAT_MODEL`, compare the new model with the current one:
[`model_evaluations/`](https://github.com/pranjallk1995/Luna_Socia/blob/main/model_evaluations/README.md) answers a fixed set of made-up
conversations with both, through Socia's own prompt and `create_image` tool, and
scores her texting style, her language, whether she calls `create_image` when (and
only when) a picture is asked for, and time. The chat model stays resident, so check
that it fits with Luna Sentia's `model_checks/check_model.py <model> --context 8192`;
the full list of checks is in Sentia's
[Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model).
Before changing `LUNASOCIA_VISION_MODEL`, play the cat game with both (her photos of three
cats, then "who is this?"), run `model_evaluations/self_recognition.py` on photos of her and
of women drawn to look like her, and check that it fits beside her voice and face models when
the chat model has left the GPU.

### Notebooks

[`notebooks/`](https://github.com/pranjallk1995/Luna_Socia/blob/main/notebooks/README.md) runs Socia's code one step at a time in VS Code, in a container
beside the running Socia (`.devcontainer/`, with no Jupyter server or port), and shows every step's result: what the vision model is sent and answers, the
chat as each model reads it, the tokens, and the GPU while each step runs. `01_photo_flow`
follows a photo to her reply, with the faces found in it and whose they are; `02_picture_flow` follows a picture from her call to Sentia's image service;
`03_remember_training` teaches her when to remember: your labels, the LoRA fine-tune, and the
classifier, each against the same baseline. `04_memory_recall` compares what she reads of her
memory (all of it, or core lines with what a message brings up) and what she forgets, on made-up data. It has its own kernel, **Luna training (torch)**, and
keeps the models it downloads in the `luna_socia_training` volume.
Open them with **Dev Containers: Reopen in Container**. Their outputs (your chats and her pictures) are never
committed.

### Tests

```bash
docker compose build ui
docker run --rm --network none --entrypoint python -v "$PWD/ui/tests:/workspace/ui/tests:ro" \
  ghcr.io/pranjallk1995/luna-socia-ui:v1.3.0 -m unittest discover -s tests
```

## Code quality

[Luna Sentia's SonarQube](https://github.com/pranjallk1995/Luna_Sentia/wiki/Operations#sonarqube-code-quality)
analyses this repository as the project `luna-socia`: each night, and through GitHub Actions on every push to `main`
(`.github/workflows/sonar-scan.yml`, which calls Sentia's shared workflow). Each analysis runs the tests under coverage
in the app's own images first, so the dashboard shows test coverage beside bugs, vulnerabilities and code smells. Run
it by hand from the **Actions** tab, or locally with `./Luna_Sentia/luna.sh sonar socia`.

