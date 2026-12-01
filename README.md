# GardenOffline-Scenes

Community episode script (`.bin`) repository for **[GardenOffline](https://github.com/takoyune/GardenOffline)**.

- **Available scenes:** `977` `.bin` files in `scenes/`
- **Missing scenes:** See [MISSING_SCENES.md](MISSING_SCENES.md) (`298` remaining Memory / Special Memory scenes)

## Automatic Sync (Players)
You do **not** need to download this repo manually. When you run [GardenOffline](https://github.com/takoyune/GardenOffline), `private_server.exe` automatically downloads any missing `{sceneId}.bin` from this repository when you open an episode in-game and saves it to `<GameFolder>\cache\episode_scenes\`.

## How to Contribute Missing `.bin` Files
If you have read any of the scenes listed in [MISSING_SCENES.md](MISSING_SCENES.md) on your own PC:

1. Run `Play_GardenOffline.bat` once (or run `python import_besthttp_scenes.py`) to extract your read episodes into `<GameFolder>\cache\episode_scenes\{sceneId}.bin`.
2. Check if any of your `{sceneId}.bin` files are listed in [MISSING_SCENES.md](MISSING_SCENES.md) (mostly `40*` and `50*` Memory / Special Memory episodes).
3. Fork this repository, add your missing `{sceneId}.bin` file(s) into `scenes/`, and open a **Pull Request**.
   - **Never** upload `Cookies\`, `.mlgg_session.json`, `.env`, or `private_save.json` — only `{sceneId}.bin` files!
