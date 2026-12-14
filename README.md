<p align="center">
  <img src="docs/assets/images/mcloud-logo.jpg" alt="mcloud logo" width="96" height="96">
</p>

<h1 align="center">mcloudfast</h1>

<p align="center">
  The mcloud Apple Music look as a native Spotify client.<br>
  Written in Rust with egui, for Linux, macOS and Windows.
</p>

---

## What it is

mcloudfast brings the design of the [mcloud](https://github.com/mcloudHQ/mcloud)
theme to a native desktop app. There is no browser or Electron underneath:
it draws on the GPU, so it starts quickly and stays light.

- Apple Music sidebar, floating glass player, album, artist and playlist pages
- Light and dark mode
- Synced lyrics
- 10-band equalizer
- MilkDrop visualizer and Winamp skins
- Built-in playback through librespot, or Spotify's own engine through Soloist

## Build

You need [Rust](https://rustup.rs/). The repository pins the toolchain. For
the MilkDrop visualizer you also need CMake, a C++ compiler and libclang.

```sh
git clone https://github.com/mcloudHQ/mcloudfast.git
cd mcloudfast
cargo run --release
```

To build without MilkDrop:

```sh
cargo run --release --no-default-features --features soloist-native-audio
```

To look around without a Spotify account:

```sh
cargo run --features demo -- --demo --demo-show mcloud
```

## Sign in

1. Create an app in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard).
2. Add `http://127.0.0.1:8989/login` as its Redirect URI.
3. Open mcloudfast, paste the Client ID and sign in from your browser.

## Credits

- Built on [Spotifast](https://github.com/crmne/spotifast) by Carmine Paolino.
- Design from [mcloud](https://github.com/mcloudHQ/mcloud).
- Uses [egui](https://github.com/emilk/egui) and [librespot](https://github.com/librespot-org/librespot).

## License

[MIT](LICENSE). Not affiliated with Spotify or Apple.
