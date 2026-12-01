# GardenOffline-Scenes

**Bahasa:** [English](README.md) | **Bahasa Indonesia**

Repositori komunitas file script episode (`.bin`) untuk **[GardenOffline](https://github.com/takoyune/GardenOffline)**.

- **Scene tersedia:** `977` file `.bin` di folder `scenes/`
- **Scene yang masih kurang:** Lihat [MISSING_SCENES.md](MISSING_SCENES.md) (`298` scene Memory / Special Memory tersisa)

## Tempat File Ini Disimpan (Pemain)
- **Otomatis:** Kamu **tidak** perlu mengunduh repo ini secara manual. `GardenOffline` otomatis mengunduh `{sceneId}.bin` yang kurang saat kamu membuka episode di game dan menyimpannya ke `<GameFolder>\cache\episode_scenes\`.
- **Manual:** Jika kamu mengunduh repo ini sendiri, salin file `.bin` dari folder `scenes/` ke `<GameFolder>\cache\episode_scenes\`.

## Cara Ikut Menyumbang File `.bin`
Folder BestHTTP milik game resmi (`%USERPROFILE%\AppData\LocalLow\KMS\マブラヴ・ガールズガーデン\com.Tivadar.Best.HTTP.v3\LocalCache\Content\`) menyimpan file hash `content.cache`, **bukan** file `.bin`. Untuk mendapatkan file `{sceneId}.bin`:

1. Baca episode tersebut di game resmi, lalu jalankan `Play_GardenOffline.bat` sekali (atau jalankan `python import_besthttp_scenes.py`).
2. `GardenOffline` otomatis mengubah cache tersebut menjadi **`<GameFolder>\cache\episode_scenes\{sceneId}.bin`**.
3. Cek apakah file `{sceneId}.bin` milikmu ada di daftar [MISSING_SCENES.md](MISSING_SCENES.md) (`40*` dan `50*`).
4. Fork repositori ini, salin file `{sceneId}.bin` ke folder `scenes/`, lalu buat **Pull Request**.
   - **Jangan pernah** upload `Cookies\`, `.mlgg_session.json`, `.env`, atau `private_save.json` — hanya file `{sceneId}.bin`!
