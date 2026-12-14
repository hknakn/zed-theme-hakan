# Hakan themes for Zed

Two Zed themes based on the [Hakan themes for Paradev (Superset)](https://github.com/hknakn/superset-theme-hakan). Both carry the original editor, syntax, diff and terminal colors into Zed.

| Theme | Appearance |
| --- | --- |
| **Hakan** | A charcoal editor with darker window chrome, violet keywords and an indigo cursor. |
| **Hakan Light** | A cool off-white editor with a shaded sidebar, plum keywords and dark ink. |

## Install

On macOS or Linux, run these commands from the repository root.

```sh
mkdir -p ~/.config/zed/themes
cp themes/hakan.json ~/.config/zed/themes/
```

On Windows, copy [hakan.json](themes/hakan.json) into `%APPDATA%\Zed\themes\`.

Open Zed’s command palette and run **theme selector: toggle**, then choose **Hakan** or **Hakan Light**. If you already had Zed open when you copied the file, reopen it if the themes don’t appear.

To follow the system appearance, set the following in your Zed settings.

```json
{
  "theme": {
    "mode": "system",
    "light": "Hakan Light",
    "dark": "Hakan"
  }
}
```

## License

[MIT](LICENSE)
