---
name: product-demo-video
description: Create or revise animated product demos, explainers, and feature walkthrough videos. Plan scripts and storyboards, capture real product workflows, and sync motion graphics, narration, and captions for the final edit.
---

# Product Demo Video

## Find the story and prove it

1. Clarify the audience, one takeaway, target runtime, and intended delivery. For an explainer, begin with one person who needs to accomplish something and what goes wrong if they cannot. For a walkthrough, prioritize one task the viewer can repeat. For a series, give each episode its own proof point.
2. Inspect the actual product and source materials. Separate verified behavior, documented capability, and proposed behavior. Use real screens or official product screenshots for evidence; label illustrative scenes, synthetic data, and time compression. Never animate an invented success state as proof.
3. Write the narration and shot map as separate editable sources, with stable scene IDs and phrase-level motion cues. Apply the Heath brothers' *Made to Stick* SUCCESs framework for a story-driven explainer. Use [Story and motion](references/story-and-motion.md) for the review pass. If the user asked for a script or preview first, deliver that before rendering; otherwise proceed with the authorized deliverable without adding an unnecessary round trip.
4. Check the available capture, rendering and voice tools first. Follow the project's approved voice and provider choices. Use a natural pace for the final narration. If the approved route is blocked, do not silently switch to a scratch voice or use a new provider, credentials, or billing setup without authorization.

## Capture, animate, and mix

- Record a real workflow when a verified, approved test build is available; use seeded or synthetic records. Prefer repeatable capture (e.g. Playwright) for web UI; dry run with writes disabled and capture before and after evidence states. Record authorized writes only against known disposable state. If live capture is unavailable, use labeled product screenshots or clearly illustrative diagrams instead of staging evidence.
- Lock narration and measure the actual exported clips before final motion. Use the phrase cue map to drive word reveals, moving diagrams, visual cutaways and screen push-ins, not just transitions between static compositions. Stage a short proof cut covering the hook, a meaningful motion reveal, and a product proof shot before rendering the whole piece. See [Story and motion](references/story-and-motion.md).
- Use layers suited to the available tools: scripted browser capture for real UI; timeline-driven SVG, Canvas, a video editor, or Remotion where useful for custom animation. Avoid new installs unless their value justifies them and they are authorized. Keep the voice ahead of the music; choose an original or cleared instrumental bed and use accents sparingly.
- Time captions to the spoken phrases independently of kinetic text. Make one intended focal point clear at a time. Keep product evidence and captions readable on the target device.

## Verify and hand over

Inspect the encoded result, not only the timeline. Check before/action/after frames, motion timing, the decoded voice/music mix, captions, source fidelity and sensitive details. For a finished video, default to an H.264/AAC MP4 and retain useful editable sources. Report only what was actually verified and deliver privately to the requested destination; do not publish or send externally without authorization.

Read [Shot map and final QA](references/shot-map-and-qa.md) for evidence checkpoints, timing, and export verification.
