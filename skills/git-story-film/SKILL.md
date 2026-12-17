# Git Story Film — فيلم تاريخ منتج من الكوميتات

> Original consolidated skill written for Moaaz's stack (2026-12-17, Adoption Phase A). Ideas reimplemented in own wording; no code/text copied from sources. Arabic hard veto applies wherever Arabic voice/text appears: garbled pronunciation or broken shaping rejects the piece regardless of score.

**Attribution:** EverMind-AI/Raven git-story-film (Apache-2.0) format idea.

## When to use
Product/repo history film (~2 min) told from real commits, releases and dates.

## Workflow
1. Evidence first: extract real hashes, dates, release tags, contributor counts; every on-screen number traces to that extract. Illustrative numbers are labelled illustrative on screen.
2. Seven approval gates, in order: story direction → cast/character sheet → outline → first-30s storyboard with commit evidence pinned per shot → full build → HTML studio preview → final export. No gate skipped to save time.
3. Studio preview: scrub track with act colour bands, numbered shot cells, one frame per shot; reviewer can jump shot-by-shot before any final render.
4. Frame 0 is the designed cover. Captions carry the voice (muted-first viewing); fonts are licence-clean (OFL or equivalent) and recorded.
5. Chronology lint: beats must not claim a feature before its commit date; reordering for drama is labelled as flashback, never faked as sequence.

## Gates (non-negotiable)
- No invented milestones, users, or revenue. If the history is thin, the film is short — padding with fiction fails the gate.
- Export spec stated up front (resolution/fps); upscaling a low-res build and calling it 4K is a fail.

## Integration
- Runs inside existing pipelines (studio / explainer / presentation) at the named stage; it adds a lane/gate and lowers no existing rule.
- Verify output with `mp4-qa-checker` where video is produced; record evidence (report/strip/diff) in the project file.
