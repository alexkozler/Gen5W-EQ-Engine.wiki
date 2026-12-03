![The Settings page](https://raw.githubusercontent.com/alexkozler/Gen5W-EQ-Engine/main/images/settings.png)

(The app's page drawn on a real screenshot.)

## Language

At the top right. The app is in English, Korean (한국어), French (Français) and Spanish (Español).

- **Automatic** uses the head unit's language. If that is not one of the four, EQ Engine asks once, when you first
  open it, and stays in English if you choose none.
- Choosing a language applies at once, with no restart. Undo's list is emptied and Live goes off, because the
  screen is built again; the sound does not change.
- The choice is kept by updates. After an uninstall and a restart it is gone, like all settings.
- The logs and the car report stay in English (a screenshot shows the screen as it is). NEMESIS's and Android's own
  messages are not EQ Engine's and do not change with this.
- Names such as Android Auto, CarPlay, Siri and USB, and units such as Hz and dB, stay as they are in every language,
  as in the head unit's own texts. User 1-4 are 사용자 1-4, Perso 1-4 and Perfil 1-4, and French writes numbers with a
  decimal comma.

<img src="https://raw.githubusercontent.com/wiki/alexkozler/Gen5W-EQ-Engine/images/language.png" alt="The list of languages" width="420">

(Drawn on a PC from the app's own code; the car's letters look a little different.)

The Korean, French and Spanish texts were written by an AI and checked by a second one, not by native speakers.
If a text reads badly or does not fit, please [say which](https://github.com/alexkozler/Gen5W-EQ-Engine/issues): page, language and what it
should say. The texts are in [`app/res`](https://github.com/alexkozler/Gen5W-EQ-Engine/tree/main/app/res), one folder for each language.

## Sound

| Setting | What it does |
|---|---|
| **Equalizer** | The same switch as EQ on the EQ page: the sliders, bands and preamp. Loudness and Positional Sound keep playing |
| **Clip guard** | The same switch as on the EQ page |
| **48 kHz output** | On by default. Runs Android's main output at 48 kHz, so that Android Auto's music is not resampled. The line under it says what was measured, that CarPlay has the link, or what went wrong. [How it works](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/48-kHz-and-the-converter) |
| **Audio converter** | Stock, High or Very high (the default). Used for Bluetooth audio, and for Android Auto's music only while the output is at 44.1 kHz. [Compared](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/48-kHz-and-the-converter#the-converters-compared) |

**48 kHz output** switches within a few seconds and restarts nothing. If music is playing, there is
one short gap. CarPlay does not use it: CarPlay plays at the rate the phone sends.

**The converter** asks "Restart audio now" or "Later" (from the next audio restart or car start). A
restart is a few seconds of silence: parked only. Audio converted with Very high plays 1.6 dB
quieter, so that the conversion cannot overflow.

## EQ Engine

| Setting | What it does |
|---|---|
| **EQ Engine** | The master switch. Off stops the EQ and 48 kHz output, and from the next start the sound is completely stock until you turn it back on |
| **EQ on CarPlay** | On by default. Off: CarPlay is flat at once, and EQ Engine leaves the CarPlay app at the next car start. On: from the next car start, or at once when it was on at this car start. [How it works](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/EQ-on-CarPlay) |
| **Restart Android audio** | Restarts Android's audio server: a few seconds of silence. Needed only when a message asks for it. **Parked only, never while reversing** |
| **Factory sound settings** | Opens the car's own tone, fader and balance page. Set Bass, Midrange and Treble to Center so that EQ Engine is the only tone control |

### Which switch turns what off

| You want | Use |
|---|---|
| To compare with and without the EQ | **EQ** on the EQ page (at once) |
| Untouched sound, at once (within a few seconds right after the clip guard worked hard) | **EQ** off, [Loudness](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Loudness) off, and on [Positional Sound](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Positional-Sound) Sound moved, Stereo width and Mono bass Off |
| 48 kHz and the better converter, but no EQ | As above, everything else on ([details](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/48-kHz-and-the-converter#using-it-for-48-khz-only)) |
| CarPlay left alone | **EQ on CarPlay** off, then restart the car |
| Completely stock sound, EQ Engine still installed | **EQ Engine** off, then restart the car |
| EQ Engine gone | [Uninstall it](https://github.com/alexkozler/Gen5W-EQ-Engine#turning-it-off-and-uninstalling) |

### Turning EQ Engine back on

Off and on within one car start: Android's audio still has EQ Engine, and the EQ is back within
seconds. If Android's audio was started while EQ Engine was off, EQ Engine loads at the next car
start; the app offers to restart Android's audio now instead ("EQ Engine is on from the next car
start"). It never does that by itself.
