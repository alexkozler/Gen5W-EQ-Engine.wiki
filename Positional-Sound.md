The Position page on the rail. Everything here works on Android Auto, CarPlay and Bluetooth audio, and
plays with the EQ switch off too. These are settings of their own: not part of User 1-4, Flat or Undo.

![The Positional Sound page, with a letter on each control](https://raw.githubusercontent.com/wiki/alexkozler/Gen5W-EQ-Engine/images/position.png)

(The app's page drawn on a real screenshot.)

| | Control | What it does |
|---|---|---|
| A | **Seat** | Driver, Passenger or Off. Driver is the **left** seat and Passenger the **right** one, in any car. Tapping a front seat on the picture does the same |
| B | **Voices slider** | Where the voices come from: left, the middle, right. Drag it left and they move left. Double-tap for the middle |
| C | **Marker on the dashboard** | The same, on the picture: drag sideways anywhere below the windshield |
| D | **Arrows** | One step (0.1 ms) at a time |
| E | **Dimmed speakers** | The ones that wait for the others, and how long |
| F | **Width line** | The stereo width, drawn across the windshield. Drag it to change it; a tap does nothing |
| G | **Stereo width** | 0 % (mono) to 150 % in 10 % steps. Off is 100 %, as recorded |
| H | **Mono bass** | Off, or below 80, 120 or 150 Hz |

## Your seat and the voices

In a front seat, one side's speakers are closer, so their sound arrives first and voices are pulled
toward that side. EQ Engine lets the nearer side wait so that both arrive together. It changes no
volumes: balance and fader stay with the car's own sound page.

1. Choose your seat. The first time, the voices start in the middle, with the nearer side waiting 1.3 ms.
   That is estimated from the size of a cabin (1.1 to 1.6 ms from a front seat), not measured in a car. After
   that your last setting is kept, mirrored for the other seat.
2. Play something with a clear centered voice.
3. Move the slider until the singer is where you want. Still on your side: move it away from you.
   Pulled to the far side: move it back.

The centimeters are the same wait as a distance (sound travels about 34 cm in a millisecond). A wait set
for one seat is wrong for the other: with passengers, use Off.

Settings from a version before 0.8.2 keep the delay they had (in 0.1 ms steps, at most 2.6 ms). A position
between the seats becomes the nearer seat with that delay.

## Stereo width

Turns only what **differs** between the two speakers (the side) up or down. What they have in common
(the mid: usually the voice and the bass) stays as it is.

- **Below 100 %:** narrower. 0 % is mono.
- **Above 100 %:** wider. A sound panned to one side also gets louder there: at 150 %, a sound only
  in the left speaker comes out 1.9 dB louder. The clip guard allows for it by itself; Auto does
  when you press it (with the EQ on).

Off is the recording as it was made. If a wide setting makes the music sound hollow or the voice
distant, turn it down.

## Mono bass

Below the chosen frequency both speakers play the same bass: the side is cut there, 12 dB an octave.
Most music's deep bass is mono already, so on most songs it changes little. It matters for
recordings whose bass differs between the two sides.
