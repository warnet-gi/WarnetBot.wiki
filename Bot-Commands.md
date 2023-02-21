# 👥 General Commands
| Application command | Prefix command                  | Command Parameter                                                                                                                                                | Permission | Kegunaan                                                                            |
|---------------------|---------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|-------------------------------------------------------------------------------------|
| -                   | `war! ping`                     | -                                                                                                                                                                | Everyone   | Memberitahukan kecepatan waktu ping koneksi.                                        |
| `/help`             | `war! help`                     | -                                                                                                                                                                | Everyone   | Mengembalikan link dokumentasi wiki github WarnetBot.                               |
| `/about`            | -                               | -                                                                                                                                                                | Everyone   | Menunjukkan informasi dasar bot.                                                    |
| `/rolemembers`      | `war! rolemembers`<br>`war! rm` | `role`: `discord.Role`                                                                                                                                           | Everyone   | Memberikan daftar member yang memiliki role `role`.                                 |
| `/unix-timestamp`   | -                               | `day`: `int`<br>`month`: `int`<br>`year`: `int`<br>`hour`: `int`<br>`minute`: `minute`<br>`idn_timezoe`: `Literal["WIB (GMT+7)", "WIT (GMT+8)", "WITA (GMT+9)"]` | Everyone   | Mengembalikan kode timestamp waktu yang bisa digunakan dalam bentuk format discord. |



# 🎲 TCG Commands
| Application command             | Application command Parameter                           | Permission              | Kegunaan                                                                                              |
|---------------------------------|---------------------------------------------------------|-------------------------|-------------------------------------------------------------------------------------------------------|
| `/warnet-tcg register`          | -                                                       | Everyone                | Mendaftarkan akun discord ke database TCG Warnet.                                                     |
| `/warnet-tcg member-stats`      | `member`: `discord.Member`                              | Everyone                | Melihat data statistiks seorang member yang terdaftar di database TCG Warnet.                         |
| `/warnet-tcg leaderboard`       | -                                                       | Everyone                | Melihat leaderboard ELO semua member yang sudah mengikuti setidaknya satu match pada TCG WARNET OPEN. |
| `/warnet-tcg rules`             | -                                                       | Everyone                | Menginformasikan link dokumen ruleset TCG WARNET OPEN.                                                |
| `/warnet-tcg register-member`   | `member`: `discord.Member`                              | Admin, Mod, Event Staff | Mendaftarkan member secara manual.                                                                    |
| `/warnet-tcg unregister-member` | `member`: `discord.Member`                              | Admin, Mod, Event Staff | Menghapus pendaftaran member dari database.                                                           |
| `/warnet-tcg reset-stats`       | `member`: `discord.Member`                              | Admin, Mod, Event Staff | Reset stats member yang dipilih ke default.                                                           |
| `/warnet-tcg reset-all-stats`   | -                                                       | Admin, Mod, Event Staff | Reset semua stats member yang ada di database ke default.                                             |
| `/warnet-tcg set-match-result`  | `winner`: `discord.Member`<br>`loser`: `discord.Member` | Admin, Mod, Event Staff | Input hasil pertandingan suatu TCG dengan menentukan siapa yang menang dan kalah.                     |
| `/warnet-tcg undo-match-result` | `member`: `discord.Member`                              | Admin, Mod, Event Staff | Membatalkan hasil inputan yang sudah disubmit dengan mengembalikan perhitungan stats ke sebelumnya.   |
| `/warnet-tcg set-member-stats`  | `member`: `discord.Member`                              | Admin, Mod, Event Staff | Mengatur stats member secara manual.                                                                  |

# 🧷 Sticky Commands
| Application command | Application command parameter                                                                      | Permission      | Kegunaan                                                                         |
|---------------------|----------------------------------------------------------------------------------------------------|-----------------|----------------------------------------------------------------------------------|
| `/sticky list`      | -                                                                                                  | manage_channels | Memberikan daftar channel yang memiliki sticky message beserta isi message nya   |
| `/sticky add`       | `message`: `str`<br>`channel`: `discord.TextChannel` or `discord.ForumChannel` or `discord.Thread` | manage_channels | Menambahkan sebuah sticky message ke suatu channel.                              |
| `/sticky edit`      | `message`: `str`<br>`channel`: `discord.TextChannel` or `discord.ForumChannel` or `discord.Thread` | manage_channels | Mengedit sticky message yang sudah ada di suatu channel.                         |
| `/sticky re-send`   | `channel`: `discord.TextChannel` or `discord.ForumChannel` or `discord.Thread`                     | manage_channels | Mengirim ulang sticky message ke sebuah channel apabila sticky message terhapus. |
| `/sticky remove`    | `channel`: `discord.TextChannel` or `discord.ForumChannel` or `discord.Thread`                     | manage_channels | Menghapus sticky message yang berada di suatu channel.                           |
| `/sticky purge`     | -                                                                                                  | manage_channels | Menghapus semua sticky message yang ada di server.                               |

# 👮 Admin Commands
| Application command      | Application command Parameter                                               | Prefix command | Permission        | Kegunaan                                                                      |
|--------------------------|-----------------------------------------------------------------------------|----------------|-------------------|-------------------------------------------------------------------------------|
| `/admin give-role-on-vc` | `vc`: `discord.VoiceChannel`<br>`role`: `discord.Role`                      | -              | Admin, Mod        | Memberikan role `role` ke semua member yang tersambung ke voice channel `vc`. |
| -                        | -                                                                           | `war! ct`      | Admin, Mod, Staff | Mengembalikan topic channel tempat command ini dieksekusi dalam bentuk embed. |
| `/admin send-message`    | `message`: `str`<br>`attachment`: `discord.Attachment`<br>`spoiler`: `bool` | -              | Admin, Mod        | Meneruskan pesan secara anonim melalui bot.                                   |