# Shot map and final QA

## Prepare an editable shot map

Use one Markdown row, JSON entry, or timeline marker per beat with:

- **ID and timing:** stable scene/beat ID and estimated time range.
- **Narration:** literal spoken copy; pronunciation notes separately. Keep one thought per beat.
- **Visual source:** real screen, title card, or labeled diagram/illustration.
- **Trigger:** what happens as the line starts or reaches a key phrase; for example, click the test-only filter when saying “open requests.”
- **Checkpoint:** stable evidence to wait for before advancing, such as a table header and the expected fixture row. Use expected results only after verifying them; a success animation alone is not proof.
- **Fallback:** omit an unverified claim or use a clearly marked schematic with conditional narration.
- **Side effects:** read only, disposable write with reset, or open-and-cancel. Keep real writes out of the sequence.

Example beat: **S04 · 0:41–0:52.** “The open filter leaves two pending requests for the next shift.” Click Open on the synthetic fixture after “open filter”; wait for the pending list; hold just long enough to read both rows. Change the line before filming if the verified build uses a different label or count.

## Align voice, action, and captions

- Save approved copy independently from scratch recordings. If caching clips, key them by approved text plus voice, speed, and version, not by position alone. Keep caption copy tied to the approved text and track any phonetic synth substitutions separately. Do not store keys in a media manifest.
- Use actual clip duration, plus enough time to see the result. Schedule the action under the matching clause, then hold the result. Wait for the clip and visual checkpoint, not an arbitrary delay. Cut loading dead time or explicitly label accelerated steps if elapsing time matters.
- Trim and assemble with shot handles so a revised line can be retimed or spliced without rerunning a write. Avoid long freeze frames; shorten the copy or cut to an honest supporting view. Reserve transitions for changes of topic.
- Size for the delivery surface. Prefer consistent aspect ratio, cursor scale, and typography; ensure zooms preserve evidence. Keep captions clear of buttons and to roughly two readable lines. Do not rely on color alone to identify a result.

## Verify the actual export

1. Probe duration, video/audio tracks, frame dimensions, and caption presence or sidecar timing. Check the export starts clean and has a clean end. Review representative frames at scene boundaries and critical triggers even if a full image/contact-sheet pass is also used.
2. Play the encoded audio and compare key lines with their on-screen actions; check clipping, pacing, pronunciation, gaps, and subtitle alignment. If listening is unavailable, inspect the waveform, timing, and transcript where possible; flag any unverified voice quality and ask for a human playback review.
3. Check footage and captions for secrets, URL parameters, notifications, private names, personal data, unsupported product claims, and mislabeled staged material. Recut rather than rely on obscuring sensitive text in only one frame.
4. Deliver the verified MP4, useful caption/editing files, and any remaining caveats. Keep raw takes and media manifests out of source control unless the user asks to keep them there.

## Motion and sound cues for a revised cut

Add cue rows within a scene. For example:

| Beat | Spoken anchor | Before → after | Evidence hold | Sound |
|---|---|---|---|---|
| S04b | “two requests” | queue diagram narrows to the two real fixture rows | hold verified product crop as both labels become readable | light accent at reveal; keep music ducked |

Replace estimated cue offsets with observed offsets in the final voice export. Check the result frames before, during, and after the cue; confirm the overlay and captions do not compete with the proof. Document if an old screenshot is reused instead of recapturing the target build.
