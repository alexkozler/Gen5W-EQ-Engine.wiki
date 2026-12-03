What the controls do is on the [EQ page](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/EQ-page) page.

## Accurate sliders (Easy)

A plain graphic EQ puts one filter on each slider, and neighbouring
bands overlap, so raising several sliders overshoots: with all ten at +6 dB a plain octave EQ is
off by up to 2.8 dB at the band centres. EQ Engine solves for the filter gains that make the
response at each band's centre match its slider (an interaction matrix, then three refinement
passes). For random settings within ±12 dB the centres are within 0.04 dB (PC tests). Sliders far
apart on neighbouring bands (25 dB or more) cannot all be matched; the curve then shows what you
get.

## Expert bands are what they say

In Expert mode there is no solver: each band is its own
filter with the frequency, gain and width you set, and the bands add up, as on any parametric EQ.
The dots show each band's own setting; the orange line shows the sum.

## Mid and side

While stereo width or mono bass is set, or an Expert band is on Mid or Side, the
filter turns left and right into mid ((L+R)/2) and side ((L-R)/2), runs each band on each with its
own settings (an L+R band the same on both), scales the side by the width, cuts the side below the
mono bass frequency, and turns the two back into left and right. Moving into and out of this mode
carries the filters' state over, and the width glides over 1024 samples, so nothing clicks; a
centred signal comes back within 2 LSB of the original across the switch (PC tests). Without any
of these settings the bands run on left and right exactly as in 0.7.7, bit for bit. Auto preamp
then takes the largest level any input within full scale can reach at either speaker.

## Loudness

Two more shelves after the bands, one for the bass and one for the treble, the same on both speakers (and on
mid and side). The app works out their gains from the car's volume and moves them there over half a second.
What they are for, and where the presets come from: [Loudness](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Loudness).

## Bands one octave wide, all the way up

The common filter formula makes bands narrower near
the top of the range, so the 8 kHz and 16 kHz bands were narrower than the rest and left a dip of
about 2 dB around 11-12 kHz when both were raised. The width is corrected (Expert's peaks too),
and Easy's shelves turn over at 50 Hz and 11.3 kHz.

All ten Easy sliders at +4 dB, at 48 kHz (calculated with the filter's own code):

| | 15 Hz | 20 Hz | 12.5 kHz | 18 kHz | 20 kHz |
|---|---|---|---|---|---|
| Earlier bands | 0.7 dB | 1.5 dB | 2.1 dB | 2.1 dB | 0.6 dB |
| Peaks now | 0.7 dB | 1.5 dB | 3.7 dB | 3.4 dB | 2.1 dB |
| Shelves | 4.1 dB | 4.1 dB | 3.6 dB | 4.0 dB | 4.0 dB |

## Clean processing

- Double-precision arithmetic.
- Your boosts are handled in three stages: the preamp makes room, the clip guard catches what
  still goes over full scale, and TPDF dither is added only to samples that were changed.
- The clip guard looks 64 samples ahead (1.3 ms at 48 kHz), so it turns the level down along a ramp that ends at the
  peak instead of cutting the peak off. After the peak it holds that level for 20 ms, then brings it back with a 300 ms
  time constant, so it hardly changes the level within a bass note's cycle. In a PC test with two tones the
  distortion it adds while limiting is -95 dB or lower, at the measurement's floor. Like any limiter it makes the
  loud parts a little quieter: if you hear it working, press Auto.
- Changes do not click (in PC tests at most -53 dB of a tone, mostly at the measurement's floor). Small ones (every
  band moved by at most 3 dB and a tenth of an octave) glide over 1024 samples (21 ms at 48 kHz). For larger ones, such
  as loading another curve, adding or deleting a band, or the EQ switch while Loudness or Positional Sound plays, the
  old and the new filters run side by side and the sound crossfades from one to the other over 2048 samples (43 ms),
  because a filter half way between two very different ones would boost what neither does. In 59 PC tests with noise no
  octave rose more than 0.3 dB above the loudest of the settings involved. Where the curves shift the phase
  differently, one octave can dip meanwhile (3.8 dB at most in these tests, when a low cut was deleted).
- The wait that moves the sound (Positional Sound) glides too, 1/256 of a sample for each sample: in PC tests a tone
  dips by less than 0.4 dB while it moves, with no jump. Meanwhile the pitch of those speakers is off by 0.4 % at most
  (7 cents).
- Turning EQ Engine off or on while music plays fades over 2048 samples (Android's filter; tested on a PC).
- With the EQ off and nothing set on Positional Sound or Loudness, the audio takes a bit-exact path; the EQ switch
  then crossfades with the untouched sound over 2048 samples. With one of those set, the bands and the preamp go off
  alone, as above.
- Clipping already in the music cannot be undone: those samples arrive flat-topped, and Status
  counts them as "Arrived clipped".

## Light on the head unit

Measured on the Ioniq 5, as a share of one of its four cores:
- 0.4-0.5% with a flat EQ.
- Each band in use costs about 35 ns per stereo sample, the same in Android's audio server and in
  the CarPlay app: 20 Expert bands came to about 3-4% before 0.7.5, which runs each band over a block
  of samples, with 8-12% fewer instructions (counted in an ARM emulator) and the same output bit
  for bit.
- In mid/side mode (above) each band runs on two signals with two sets of settings; what that
  costs on the car has not been measured yet.
- The live view is an FFT of the output in 48 bands: 4096 points for the lower bands and 1024 for those
  from about 600 Hz, about 47 times a second at 48 kHz. Up to 0.8.0 it was one 4096-point FFT about 22 times a
  second, which added about 1.5% while the EQ page showed it; what it adds now has not been measured on its
  own. Each reading is shown when its middle is heard: at 48 kHz about 0.17 s (the speaker link's buffer)
  after the filter has processed it.
