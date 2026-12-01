What each page and button does, how it works underneath, and what to do when something is wrong.
This describes **EQ Engine 0.8.2**. For installing, updating and uninstalling, see the
[project README](https://github.com/alexkozler/Gen5W-EQ-Engine#install).

## Using it

| Page | What is in it |
|---|---|
| [EQ page](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/EQ-page) | Easy and Expert, the preamp and Auto, Clip guard, Live, User 1-4, Curves on USB, Undo |
| [Positional Sound](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Positional-Sound) | Your seat, where the voices come from, stereo width, mono bass |
| [Loudness](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Loudness) | More bass and treble at low car volume, and where its presets come from |
| [Settings](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Settings) | Equalizer, 48 kHz output, the converter, EQ on CarPlay, restarting audio, turning EQ Engine off |
| [Status and Diagnostics](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Status-and-Diagnostics) | What each tile means, logs, the car report, screenshots |
| [Troubleshooting](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Troubleshooting) | By symptom and by message, plus common questions |

## How it works

| Page | What is in it |
|---|---|
| [How the EQ works](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/How-the-EQ-works) | Accurate sliders, mid and side, clean processing, what it costs the head unit |
| [EQ on CarPlay](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/EQ-on-CarPlay) | Why CarPlay needs its own route, and how it gets along with other add-ons |
| [48 kHz and the converter](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/48-kHz-and-the-converter) | What a stock car does to Android Auto's music, the switch, and the converters measured |
| [Building from source](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Building-from-source) | What the build needs, the tests, and the repository layout |

## First steps

1. Play some music and open **Status**. With Android Auto, the Output tile should say "48 kHz,
   unconverted"; with CarPlay, "CarPlay, 44.1 kHz" (or 48 kHz).
2. Open **Settings > Factory sound settings** and set Bass, Midrange and Treble to Center, so that
   EQ Engine is the only tone control.
3. Open **EQ**, stay in Easy, and move one slider at a time. Press **Auto** when you are done.
4. **Press and hold User 1** to save it.

> [!IMPORTANT]
> Restarting Android's audio also restarts the rear camera's service, which runs in the same
> process. Do it parked, never while reversing. EQ Engine never does it unless you ask.
