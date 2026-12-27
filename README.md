# Bulgarian (Phonetic) from Windows, for macOS

The Windows **Bulgarian (Phonetic)** keyboard layout, ЧШЕРТЪ, as a macOS input source. Letters, punctuation and Caps Lock behave as they do on Windows, including `„ “`, `№`, `€`, `§`, `–` and `ѝ`.

> **Status:** every typing key was compared with the Windows layout (`KBDBGPH.DLL`) in all Shift and Caps Lock combinations. It has not been tested on a Mac yet. Reports are welcome in Issues.

![Keyboard layout](keyboard.svg)

## Which version do I need?

The bundle contains two layouts:

| Layout | Use it if |
|---|---|
| **Bulgarian Phonetic Windows** | There is no extra key between left Shift and Z (ANSI, US-style) |
| **Bulgarian Phonetic Windows ISO** | There is an extra key between left Shift and Z (ISO, most European keyboards) |

If the key left of `1` types `ѝ` instead of `ю`, switch to the other version.

## Installation

1. Click **Code → Download ZIP** and unzip it.
2. In Finder, press **Cmd+Shift+G** and go to `~/Library/Keyboard Layouts`. Create the folder if it does not exist.
3. Copy `Bulgarian Phonetic Windows.bundle` into it.
4. Log out and back in.
5. Open **System Settings → Keyboard → Input Sources → Edit → +**, look under **Bulgarian** or **Others**, and add your version.

## Layout

```
ю 1 2 3 4 5 6 7 8 9 0 - =        Ю ! @ № $ % € § * ( ) – +
   ч ш е р т ъ у и о п я щ ь        Ч Ш Е Р Т Ъ У И О П Я Щ ѝ
    а с д ф г х й к л ; '            А С Д Ф Г Х Й К Л : "
  ѝ з ж ц в б н м , . /            Ѝ З Ж Ц В Б Н М „ “ ?
```

- Capital `Ь` is Caps Lock + `\`, and capital `Ѝ` is Caps Lock + Shift + `\`, as on Windows.
- The `ѝ` key left of `з` exists only on ISO keyboards.
- The numpad decimal key types `,`.

## Additions for macOS

- **Option** types the US character on that key, such as `[`, `]`, `&`, `#` or `<`.
- **Cmd** and **Ctrl** shortcuts use the QWERTY positions, so Cmd+C and Cmd+V work as usual.

## Not the layout you use?

This is Windows' *Bulgarian (Phonetic)*. It is not *Bulgarian (Phonetic Traditional)*, which has `я` on Q and `в` on W.

## License

[MIT](LICENSE)
