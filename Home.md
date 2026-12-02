What each page and button does, how it works underneath, and what to do when something is wrong.
This describes **EQ Engine 0.8.4**. For installing, updating and uninstalling, see the
[project README](https://github.com/alexkozler/Gen5W-EQ-Engine#install).

> [!NOTE]
> **English** · The app is in English, Korean, French and Spanish:
> [Language](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Settings#language). This manual is in English and uses the English names of the pages and buttons.
>
> **한국어** · 앱을 한국어로 사용할 수 있습니다(**설정 > 언어**). [설치 안내](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/%EC%84%A4%EC%B9%98-%28%ED%95%9C%EA%B5%AD%EC%96%B4%29). 이 설명서는 영어로 되어 있으며, 페이지와 버튼 이름도 영어로 적혀 있습니다.
> 앱에서 같은 이름을 보려면 앱 언어를 잠시 English로 바꾸세요.
>
> **Français** · L'app est disponible en français (**Réglages > Langue**). [Installation](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Installation-%28fran%C3%A7ais%29). Ce manuel est en anglais et donne les noms anglais
> des pages et des boutons : pour les retrouver, choisissez English dans l'app un moment.
>
> **Español** · La app está disponible en español (**Ajustes > Idioma**). [Instalación](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Instalaci%C3%B3n-%28espa%C3%B1ol%29). Este manual está en inglés y usa los nombres en inglés
> de las páginas y los botones: para encontrarlos, elija English en la app por un momento.

## Using it

| Page | What is in it |
|---|---|
| [EQ page](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/EQ-page) | Easy and Expert, the preamp and Auto, Clip guard, Live, User 1-4, Curves on USB, Undo |
| [Positional Sound](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Positional-Sound) | The sound moved left or right, stereo width, mono bass |
| [Loudness](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Loudness) | More bass and treble at low car volume, and where its presets come from |
| [Settings](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Settings) | Equalizer, 48 kHz output, the converter, EQ on CarPlay, restarting audio, turning EQ Engine off, the language |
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
