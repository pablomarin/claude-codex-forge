# Story, motion, and sound

## Build the story before the timeline

Use the [Heath brothers' Made to Stick model](https://heathbrothers.com/wp-content/uploads/resources/mts-made-to-stick-model.pdf) as an editorial pass, not six sections or six slides:

| Principle | Editing decision |
|---|---|
| Simple | Write the one sentence a viewer should remember and cut tangents that do not support it. |
| Unexpected | Open on the moment a reasonable expectation breaks, then earn an answer. |
| Concrete | Show a decision, record, permission, error, or changed outcome rather than a list of abstract features. |
| Credible | Show an observable product state, reviewed technical source, or measured comparison. Label composites and estimates. Do not make up metrics, outcomes, or customer quotes. |
| Emotional | Make it clear who has something at stake and why fixing it matters to them. |
| Stories | Follow the same person, object, or task from setup, through obstacles, to resolution. Pay off the opening image or question. |

The authors’ [presentation guide](https://docs.google.com/presentation/d/126OfZGOv_2Pg183ZQS_NsE_WfyD77gRTQHEDT8IEfyw/htmlpresent) puts the idea up front, makes the problem visible through a person, anchors numbers in the story, and closes with a way to act. Reveal the one-sentence product promise soon after the opening tension; save the resolution, not the premise, for the ending.

Use contrast rather than lists: show the slow/risky path, reveal the new choice, then replay the same moment with a verifiable result. For enterprise products this can be an illustrative request or incident with synthetic data, followed by real product UI proof and an explicit boundary between the two. Cite sources near factual claims in supporting materials; don't read source names aloud unless they help the story. For a feature tour, use a shorter problem-to-proof arc rather than forcing a dramatic setup.

## Turn words into motion cues

For each scene, choose the new idea, the exact narrated word that triggers the reveal, the meaningful before and after frames, and how long a viewer needs to see the result. Cue names refer to actual audio time after recording. Mark beat and shot handles so edits can move without rewriting visuals. Prioritize these devices when they convey a change:

- **Kinetic type:** bring in a short keyword or phrase at its spoken onset, settle it quickly, and keep full captions separately. Use strong hierarchy and contrast; don't make the viewer read the script twice.
- **Data or architecture in motion:** draw a path, move a token along it, collapse clutter, pop in a rule or tool result, or use a tint change with labels to communicate a state transition. Use the same visual object across shots when it represents the same request.
- **Product evidence:** cut or match-move from an explanation to the corresponding product screen; isolate the relevant UI via a crop, spotlight, or pointer. Hold the actual evidence long enough to read; then move on. Keep authentic colors/labels where they carry meaning and avoid covering evidence with effects.
- **Transitions:** use a cut for a new beat, or a match cut when the viewer should track an object. Reserve more elaborate moves for an important reveal. Use layered movement, easing, brief anticipation, and staggered entries only where they guide the eye. Avoid looping background activity that competes with narration, flashing patterns, and slide-sized paragraphs.

Watch an available reference at normal speed and sample the key frames if permitted. Note an observed technique, timestamp, and intended adaptation, not an imitation of branding, music, or footage. Identify captions-only or blocked references as such. To reproduce timing, make animation deterministic from the frame/time and use the measured voice offsets. In HTML/SVG/Canvas, drive transforms, paths, and opacity from that clock. If already available or worth adding, [Remotion interpolation](https://www.remotion.dev/docs/interpolate) and [spring easing](https://www.remotion.dev/docs/spring) give frame-based control. [Playwright recording](https://playwright.dev/docs/videos) captures UI; it isn't by itself a motion design editor. For technique, see [Adobe's text animation guide](https://www.adobe.com/learn/after-effects/web/creating-animating-text).

## Mix for intelligibility

Choose a musical arc that reinforces the story: lean intro, quieter question/technical passage, lift into resolution. Prefer an original or appropriately licensed instrumental; retain source and rights or attribution details privately. Don't extract audio from social links or use reference songs without clearance. Add a few intentional clicks or transitions where they clarify cause and effect, not under every word. Duck music during voice and check a low-volume phone playback for clarity. Keep dialogue, music, and FX as separate tracks when possible; don't pitch or slow the approved voice to fill a dull shot. [FFmpeg's filters](https://ffmpeg.org/ffmpeg-filters.html) support ducking, mixing, and loudness measurements.

## Prove the edit before delivering

Render one short sample with a real phrase-level reveal, one product evidence state, and the intended voice-and-music level. Then check the full encoded film at normal playback: does the story still work with eyes away, and do the visuals still explain the main sequence with sound off? Spot-check the frame just before a cue, the reveal, and its readable hold. Compare to the approved source and inspect captions, framing, music rights, dialogues, and actual product claims. If playback or a source is inaccessible, say exactly what you could verify rather than implying the review was complete.
