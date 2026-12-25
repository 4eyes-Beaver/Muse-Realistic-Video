---
name: muse-realistic-video
description: Use when writing Muse Video 2 prompts for realistic "phone footage" clips, or when a clip longer than one generation must be joined from segments without visible seams.
---

# Muse realistic video

Ask the model for a moment of real life, filmed by a person who was there.

## Credit

The real-moment method is adapted from [@gokayfem's Muse Video 2 realism guide](https://x.com/gokayfem/status/2133503846487846987) and [@billelxyz's realism guide](https://x.com/billelxyz/status/2134231591895322866). This skill adds segment chaining, a light map, physics rules and post repair.

## 1. Story

1. Name the mechanism in five words or fewer, for example "answer arrives in two parts".
2. Enter late. The first line comes in the first seconds.
3. Give each beat one intention.
4. Save the last seconds for the listener's face.
5. End in the middle of life. No final pose.

## 2. Prompt blocks, in order

1. What the footage is and why it exists.
2. Place, date and people, each with worn details and a task.
3. Light: where each source is, which cheek is bright, where shadows fall.
4. Camera: who holds it, and one or two flaws with a physical cause.
5. Sound: three or four named sources, each line spoken once, spare time left to room noise.
6. Timed beats.
7. Ending: action continues, recording stops, no captions or interface.

Keep each prompt below 4,000 characters.

## 3. Rules that hold the picture together

- **Physics:** nothing moves without a cause. Paper moves only in hands.
- **Camera:** a hand holds the phone. Irregular sway, late framing, no gimbal glide.
- **Speech:** write the hesitations. A small child does not say a long sentence smoothly.
- **Presence:** an off-camera person can exist through sound, shadow and eyeline.

## 4. Join segments

1. Use one still as the only identity reference for segment A.
2. Start each new segment from the real last frame of the approved one.
3. Cut on a calm face with a closed mouth. Never cut in a word or a gesture.
4. Keep the face large at each join.
5. Open each segment with a hold where almost nothing changes.
6. Approve one segment before you generate the next.

## 5. Repair after generation

Tools used for the example: Claude Code with [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill).

- **Measure the speech:** whole-file loudness can read even while voices do not. In the example, dialogue levels differed by 11 dB.
- **Colour:** correct by colour family with a fixed LUT, against segment A. Per-frame masks flicker.
- **Sound:** level the speech per segment, match the noise floors, use one continuous room tone.
- **Check:** watch each join at full size, frame by frame. Numbers support the eye and do not replace it.

## 6. Limits

- Independent generations do not lock colour or voice.
- Small drawings and props can redraw between segments.
- No post process fixes wrong words or lip sync.

## 7. Publish with care

- State that the clip is AI-generated, in the first line and with the platform label.
- Do not use the likeness of a real child.

## Example

[Full prompts for a chained Christmas clip](examples/jay-prompts.md)
