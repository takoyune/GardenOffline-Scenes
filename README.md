# GardenOffline-Scenes

Community episode script (`.bin`) repository for **[GardenOffline](https://github.com/takoyune/GardenOffline)**.

- **Available scenes:** `977` `.bin` files in `scenes/`
- **Missing scenes:** See [MISSING_SCENES.md](MISSING_SCENES.md) (`298` remaining Memory / Special Memory scenes)

## Where These Files Go (Players)
- **Automatic:** You do **not** need to download this repo manually. `GardenOffline` downloads missing `{sceneId}.bin` files automatically when you open an episode in-game and saves them into `<GameFolder>\cache\episode_scenes\`.
- **Manual:** If you download this repo yourself, copy the `.bin` files from `scenes/` into `<GameFolder>\cache\episode_scenes\`.

## How to Contribute Missing `.bin` Files
The official game's BestHTTP folder (`%USERPROFILE%\AppData\LocalLow\KMS\マブラヴ・ガールズガーデン\com.Tivadar.Best.HTTP.v3\LocalCache\Content\`) stores hashed `content.cache` files, **not** `.bin` filenames. To get `{sceneId}.bin` files to upload:

1. Read the episode in the official game, then run `Play_GardenOffline.bat` once (or run `python import_besthttp_scenes.py`).
2. `GardenOffline` converts those cached episodes into **`<GameFolder>\cache\episode_scenes\{sceneId}.bin`**.
3. Check if any of your `{sceneId}.bin` files are listed in [MISSING_SCENES.md](MISSING_SCENES.md) (`40*` and `50*`).
4. Fork this repository, copy those `{sceneId}.bin` file(s) into `scenes/`, and open a **Pull Request**.
   - **Never** upload `Cookies\`, `.mlgg_session.json`, `.env`, or `private_save.json` — only `{sceneId}.bin` files!

---

## Panduan Bahasa Indonesia

- **Di mana file ini disimpan:** Pemain tidak perlu download repo ini secara manual karena `GardenOffline` otomatis mengunduh file `.bin` yang kurang ke `<GameFolder>\cache\episode_scenes\`. Jika download manual, salin isi folder `scenes/` ke `<GameFolder>\cache\episode_scenes\`.
- **Cara ikut menyumbang file `.bin`:**
  1. Baca episode di game resmi, lalu jalankan `Play_GardenOffline.bat` sekali (atau jalankan `python import_besthttp_scenes.py`).
  2. File otomatis diekstrak menjadi `<GameFolder>\cache\episode_scenes\{sceneId}.bin` (karena folder cache BestHTTP aslinya masih berupa file hash `content.cache`).
  3. Cek [MISSING_SCENES.md](MISSING_SCENES.md), fork repo ini, masukkan file `{sceneId}.bin` ke `scenes/`, lalu buat **Pull Request** *(jangan pernah upload `Cookies\`, `.mlgg_session.json`, atau `private_save.json`)*.

