# Installing Juusei to Diamond, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Juusei to Diamond (Japan)** (UCJS-10092), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Juusei to Diamond (Japan).iso` | 737,017,856 bytes | `9a11c6353ecb388400dc8a2347b21ba478cf676f` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PSP emulator such as PPSSPP, or a PSP with custom firmware that runs unencrypted EBOOTs.

## What is in the zip

| File | What it is |
|---|---|
| `JuuseiToDiamond-EN-v1.0.xdelta` | The patch |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Juusei to Diamond (Japan).iso`
2. XDelta patch = `JuuseiToDiamond-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Juusei to Diamond (English).iso`.

### With the command line

```
xdelta3 -d -s "Juusei to Diamond (Japan).iso" "JuuseiToDiamond-EN-v1.0.xdelta" "Juusei to Diamond (English).iso"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Juusei to Diamond (English).iso` | 737,017,856 bytes | `0fd94ebf90c7bc8ae324401454cf80b6a5e926ee` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Saves on the memory stick work.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
