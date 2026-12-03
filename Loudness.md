Hearing is less sensitive to low and very high frequencies when music plays quietly, so music that
sounds right at a normal volume sounds thin when you turn it down. Loudness gives some of that back
at low car volume and takes it away again as you turn the volume up. It is off by default, works on
Android Auto, CarPlay and Bluetooth audio (reading the car's volume has been seen with Android Auto and CarPlay;
Bluetooth audio not yet), and is not part of User 1-4, Flat or Undo.

![The Loudness page, with a letter on each control](https://raw.githubusercontent.com/wiki/alexkozler/Gen5W-EQ-Engine/images/loudness.png)

(The app's page drawn on a real screenshot.)

| | Control | What it does |
|---|---|---|
| A | **On / Off** | The whole feature. It has nothing to do with the EQ switch on the EQ page: Loudness plays with the EQ off too |
| B | **Now** | The car's volume and what is added at it |
| C | **Graph** | How much bass and treble is added at each car volume. The tinted part is where it acts, the dashed line is the volume now. Drag the two points sideways |
| D | **Low** | At this volume and below, all of it is added |
| E | **Normal** | From this volume up, nothing is added. Between the two it changes smoothly |
| F | **Gentle, Moderate, Strong** | Starting points (below). Changing an amount, a frequency or a volume makes it **Custom**; tapping Custom keeps what is set |
| G, H | **Bass, Treble** | The most that is added, in 0.5 dB steps. Tap the frequency to change where it starts |
| I | **Headroom** | How much the preamp is lowered now to make room for the lift: the larger of the bass and treble added at this volume. All of it at and below Low, less as the volume goes up, nothing from Normal. It does not move the preamp slider |

On the [EQ page](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/EQ-page), the live view shows what Loudness adds as a violet strip along its top, and the
headline says how much.

## Where the presets come from

> [!IMPORTANT]
> **The presets' bass and treble are calculated from a standard. They were not measured or tested on
> the sound system of any Hyundai, Kia or Genesis car.** Treat them as starting points and change them
> to taste.

They come from ISO 226, *Normal equal-loudness-level contours*: how loud each frequency must be to
sound as loud as a 1 kHz tone. The contours flatten as the level goes up, so the difference between
two of them is the bass and treble that go missing when the same music plays quieter.

| Preset | For music this much quieter than normal | Bass | Treble |
|---|---|---|---|
| **Gentle** | 5 dB | +2.0 dB | +1.0 dB |
| **Moderate** | 10 dB | +3.5 dB | +1.5 dB |
| **Strong** | 15 dB | +5.5 dB | +2.0 dB |

The bass shelf's midpoint is 200 Hz and the treble shelf's 10 kHz. They are the filter's own two
shelves fitted to the standard's difference from a reference of 80 phon, with an rms error of 0.2 dB
(Gentle) to 0.5-0.6 dB (Strong) from 40 Hz to 12.5 kHz. The standard ends at 12.5 kHz, and nothing more
is added above what it says there. ISO 226:2023 was used; the 2003 edition gives the same presets
within 0.5 dB. The amounts are in 0.5 dB steps.

The calculation is in the repository: [`tools/loudness/iso226_presets.py`](https://github.com/alexkozler/Gen5W-EQ-Engine/blob/main/tools/loudness/iso226_presets.py) (run it to see every figure;
the build checks that the app's presets match it).

**What is not known: how loud your car is.** The standard works with real loudness, and EQ Engine only
knows the car's volume number. How many dB one volume step is has not been measured, the steps are not
equal, and they may differ between cars and amplifiers. All three presets put Low at 3 and Normal at 12:
about what suited one Ioniq 5 with aftermarket speakers. Amounts for music 10, 20 and 30 dB quieter were
too strong there, so the presets are for half that. Set Normal to the volume you usually listen at when
you listen properly, and Low to your low volume.

## What to expect

- The standard is about single tones heard from the front by people with normal hearing. Music, road
  noise and the car's own tuning are not in it.
- The preamp goes down by the lift, so at low volume the rest of the music plays that much quieter (at most by the
  larger of Bass and Treble); turn the car's volume up a step if you miss it. In exchange the lift has room, and the
  clip guard should seldom have to turn loud recordings down for it (in PC tests). (When the clip guard made the room instead, it was
  turning the music down 60 to 100 % of the time on an Ioniq 5 with bass +3.5 and treble +2.0 dB.)
- EQ Engine reads the car's volume from the factory audio service and changes nothing there. It follows the music's
  volume: during a navigation prompt, or while nothing plays, it keeps the music's.
