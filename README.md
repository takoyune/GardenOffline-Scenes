# GardenSandbox-Scenes

**Language:** **English** | [Bahasa Indonesia](README.id.md)

Community episode script (`.bin`) repository for **[GardenSandbox](https://github.com/takoyune/GardenSandbox)**.

- **Available scenes:** `977` `.bin` files in `scenes/`
- **Missing scenes:** See [MISSING_SCENES.md](MISSING_SCENES.md) (`298` remaining Memory / Special Memory scenes)

## Where These Files Go (Players)
- **Automatic:** You do **not** need to download this repo manually. `GardenSandbox` downloads missing `{sceneId}.bin` files automatically when you open an episode in-game and saves them into `<GameFolder>\cache\episode_scenes\`.
- **Manual:** If you download this repo yourself, copy the `.bin` files from `scenes/` into `<GameFolder>\cache\episode_scenes\`.

## How to Contribute Missing `.bin` Files
The official game's BestHTTP folder (`%USERPROFILE%\AppData\LocalLow\KMS\マブラヴ・ガールズガーデン\com.Tivadar.Best.HTTP.v3\LocalCache\Content\`) stores hashed `content.cache` files, **not** `.bin` filenames. To get `{sceneId}.bin` files to upload:

1. Read the episode in the official game, then run `Play_GardenSandbox.bat` once (or run `python import_besthttp_scenes.py`).
2. `GardenSandbox` converts those cached episodes into **`<GameFolder>\cache\episode_scenes\{sceneId}.bin`**.
3. Check if any of your `{sceneId}.bin` files are listed in [MISSING_SCENES.md](MISSING_SCENES.md) (`40*` and `50*`).
4. Fork this repository, copy those `{sceneId}.bin` file(s) into `scenes/`, and open a **Pull Request**.
   - **Never** upload `Cookies\`, `.mlgg_session.json`, `.env`, or `private_save.json` — only `{sceneId}.bin` files!
