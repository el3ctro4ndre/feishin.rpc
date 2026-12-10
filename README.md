<div align="center">

# Feishin RPC

### Your Feishin listening session, live on Discord.

Bring the track playing in **Feishin** to your **Discord Rich Presence** — with artwork, an accurate elapsed timer, and automatic reconnection when Discord restarts.

**Windows · C · Discord Rich Presence · Feishin**

</div>

---

## The music you play, the status your friends see

Feishin RPC listens to Feishin's local remote-control stream and updates Discord as playback changes. It runs quietly in the Windows notification area, so your presence follows your music without getting in the way.

### Features

- **Live track details** — shows the current title and artist.
- **Synchronized elapsed time** — starts from Feishin's current playback position and corrects after seeking or resuming.
- **Album artwork** — uses the image URL supplied by Feishin when Discord can reach it.
- **Custom app badge** — display your Discord application's small Rich Presence image.
- **Automatic recovery** — retries Feishin connections and reconnects to Discord if the client starts later or restarts.
- **Lightweight tray app** — no installer or extra runtime required; exit from the notification-area menu.

## Get started

### Requirements

- Windows
- Feishin desktop
- Discord desktop
- A Discord application

### 1. Enable Feishin's remote server

In Feishin, open **Settings → Window → Remote** and enable **Remote Control Server**. Choose a port, username, and password. The default port is `4333`.

### 2. Configure Discord

Create an application in the [Discord Developer Portal](https://discord.com/developers/applications) and copy its **Application ID**. To show a custom small badge, upload `icon.png` under **Rich Presence → Art Assets** and use the asset key in the configuration below.

### 3. Configure and launch

Fill in `config.json` your own Feishin credentials and Discord Application ID:

```json
{
  "feishin_port": 4333,
  "feishin_username": "YOUR_FEISHIN_USERNAME",
  "feishin_password": "YOUR_FEISHIN_PASSWORD",
  "discord_client_id": "YOUR_DISCORD_APPLICATION_ID",
  "discord_small_image": "logo",
  "discord_small_text": "feishin.rpc"
}
```

Set `discord_small_image` to the asset key you uploaded. Start `MusicPresence.exe`; the app appears in the Windows notification area. Right-click its icon to exit.

## Album artwork notes

Feishin supplies the current track's artwork URL. Discord fetches external Rich Presence images through its image proxy, so the URL must be reachable by Discord. Artwork served only from `localhost`, a private network address, or a login-protected endpoint may not appear. Track title, artist, and timer continue to work without the cover.

## Contributing

Bug reports and focused pull requests are welcome. When reporting an issue, include your Windows version, Feishin version, and a description of what the tray icon or Discord presence does. **Never include your `config.json` or Feishin password.**

## License

Unless otherwise noted, Feishin RPC is licensed under the MIT License. See [`LICENSE`](LICENSE) for the full text.

---

<div align="center">

**Now playing in Feishin. Now visible on Discord.**

</div>
