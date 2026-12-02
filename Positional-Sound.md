The Position page on the rail. Everything here works on Android Auto, CarPlay and Bluetooth audio, and
plays with the EQ switch off too. These are settings of their own: not part of User 1-4, Flat or Undo.

![The Positional Sound page, with a letter on each control](https://raw.githubusercontent.com/wiki/alexkozler/Gen5W-EQ-Engine/images/position.png)

(The app's page drawn on a real screenshot.)

| | Control | What it does |
|---|---|---|
| A | **Slider** | Moves the sound: drag it left and the sound moves left, drag it right and it moves right. Off, in the middle, is as recorded; the dots half way are 1.3 ms. Double-tap for Off |
| B | **Center for** | Driver (the **left** seat) or Passenger (the **right** one), in any car: moves the sound to where you last left it for that seat, at first 1.3 ms (after an update: the delay you had, if it was 0.8 to 1.8 ms). Tapping a front seat on the picture does the same |
| C | **Arrow on the dashboard** | The same move, on the picture: drag sideways anywhere below the windshield |
| D | **Sound moved** | Off, and ◀ ▶: one step (0.1 ms) left or right |
| E | **Dimmed speakers** | The ones that wait for the others, and how long |
| F | **Width line** | The stereo width, drawn across the windshield. Drag it to change it; a tap does nothing |
| G | **Stereo width** | 0 % (mono) to 150 % in 10 % steps. Off is 100 %, as recorded |
| H | **Mono bass** | Off, or below 80, 120 or 150 Hz |

## Moving the sound

In a front seat, one side's speakers are closer, so their sound arrives first and voices are pulled
toward that side. Moving the sound away from you makes the nearer speakers wait, up to 2.6 ms, so that the
voices come to the middle in front of you. It changes no volumes: balance and fader stay with the car's own
sound page.

1. Tap **Driver** or **Passenger**. At first that moves the sound 1.3 ms, to the right for the driver and
   to the left for the passenger. That is estimated from the size of a cabin (1.1 to 1.6 ms from a front seat),
   not measured in a car.
2. Play something with a clear centered voice, and listen from that seat.
3. Move the sound until the singer is in front of you. Still on your side: move it further away from you.
   Pulled to the far side: move it back.

While the sound is moved about as far as a front seat needs (0.8 to 1.8 ms), that seat is lit on the picture. A
move in that range that has stood for two seconds is remembered for its seat, and the seat's chip brings it
back later. (While a seat is lit, its chip changes nothing.)

**Moving it further to your own side changes little.** From the driver's seat the left speakers are heard first
already, so left of Off there is not much to hear; from the passenger's seat the same goes for right of Off.

The centimeters are the same wait as a distance (sound travels about 34 cm in a millisecond). A sound
centered for one seat is off for the other: with passengers, set Sound moved to Off.

While you drag, the waiting speakers glide to the new time: one step takes about 0.03 s, the whole range about
0.7 s. [Why](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/How-the-EQ-works#clean-processing).

Settings from an older version keep the delay they had (in 0.1 ms steps, at most 2.6 ms).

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
