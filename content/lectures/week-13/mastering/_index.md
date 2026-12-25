+++
title = "Mastering and loudness"
outputs = ["Reveal"]
+++

# Mastering and loudness

---

## What mastering is for

- The last round of processing before release
- A second set of ears on the whole mix
- Consistent tone and level from song to song
- Song order, spacing, fades and metadata
- The right files for each place it will be heard

---

## Before you send a mix

- Fix balance problems in the mix, not in the master
- Leave headroom. No clipping on the mix bus
- Turn off the limiter you added only for loudness
- Export at the session sample rate, 24-bit or higher
- Listen all the way through, start and tail included

{{% note %}}
If a mastering engineer asks for something different, do what they ask.
{{% /note %}}

---

## A simple mastering chain

1. EQ for broad tonal changes
2. Gentle compression, only if it needs glue
3. Stereo adjustments, if any
4. Limiter last, to set level and catch peaks
5. Dither when you reduce the bit depth

Make small moves. A dB or two goes a long way here.

---

## Measuring loudness

| Meter | What it tells you |
| --- | --- |
| LUFS-I | Average loudness of the whole song |
| LUFS-S | Loudness over the last 3 seconds |
| True peak (dBTP) | Peaks, including those between samples |

In Reaper, use the `Loudness Meter Peak/RMS/LUFS` JS plugin.

---

## Streaming normalization

- Many services play songs back at a matched loudness
- Spotify's default is about -14 LUFS integrated
- A louder master gets turned down, and keeps its lost transients
- Keep true peak around -1 dBTP to survive encoding

{{% note %}}
Our master-bus exercise aims around -10 LUFS-I, which is common for loud commercial releases. Compare that with a -14 version at matched volume and decide what you prefer.
{{% /note %}}

---

## Who masters it?

- **You.** Cheap, but you bring the same ears and room
- **A mastering engineer.** Fresh ears and a better room
- **An automated service.** Fast, with no conversation about what you want

---

## Judging a master

- Match the volume before you compare
- Check the loudest section for pumping and distortion
- Check that the kick and snare still hit
- Compare against your reference mixes
- Listen on speakers, headphones and something small

---

## Watch

- [Mastering Kendrick Lamar's "HUMBLE" with Mike Bozzi](https://www.youtube.com/watch?v=PBcAwVrX5GQ)
- [Mastering Pharrell Williams' "Happy"](https://www.youtube.com/watch?v=9w6sdNs58tc)
- [Mike Senior, chapter 19 listening examples](https://cambridge-mt.com/ms/ch19/)

## Try it

Master your class song mix, then compare it with the unprocessed bounce at matched volume.
