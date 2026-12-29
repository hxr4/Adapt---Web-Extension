# Maintainer verification

## Scope

This contribution adds an optional guided profile flow and a developer-only workflow for pre-rendered ElevenLabs narration. It does not replace arbitrary webpage read-aloud with cloud synthesis. Existing browser speech and content scripts are unchanged.

| Check | Result |
| --- | --- |
| Nine fixed questions match existing profile checkbox IDs | Pass |
| No additional extension permissions, remote host permissions or worker | Pass |
| Draft answers, backward navigation and explicit review | Pass |
| Approved clip selection; reject stale, unapproved and injected paths | Pass |
| Unavailable recording / manifest fallback to local speech | Pass |
| Stop cancels old playback and suppresses stale fallback | Pass (mock playback) |
| ElevenLabs endpoint and model/preset request construction | Pass (mock HTTP) |
| Failed HTTP request does not retry automatically | Pass (mock HTTP) |
| Review workflow and SHA-256 integrity / tamper checks | Pass (mock audio) |
| JavaScript syntax | Pass |
| Fixed catalog dry run | 11 clips / 1,022 characters; no network requests |
| Real ElevenLabs API generation and human listening | Pending; no credentials available |
| Packaged audio verification | 0/11 approved; intentionally incomplete |
| Manual Chromium installation, visual and playback checks | Pending |

Tests: `node --test tests/questionnaire.test.cjs` (11 passed). Tests use mocked responses and synthetic MP3-like bytes, not real speech. They establish orchestration behavior, not ElevenLabs service availability, codec quality or actual browser playback.

## Pre-merge checklist

- [ ] Confirm the nine prompts and prototype wording with the upstream maintainer.
- [ ] Confirm voice selection and redistribution rights.
- [ ] Generate 11 MP3 files with the developer-side tool and listen to every clip.
- [ ] Approve reviewed clips and run `node scripts/generate-audio.cjs --verify` (must report 11/11).
- [ ] Load unpacked in Chromium. Enable Adapt, open the profile, and walk through all nine questions.
- [ ] Verify yes/no/back/replay/stop/exit, tab navigation and focus; confirm preferences persist only after explicit review and Save Profile.
- [ ] Verify recorded audio plays in an offline browser; confirm text and local voice fallback when clips are absent.
- [ ] Verify the existing webpage read-aloud and supported styling features still work; no claim that prototype preferences are functional.
- [ ] Inspect DevTools Network: no calls to ElevenLabs from the extension.
- [ ] Confirm no credential or unreviewed recording is tracked.

Leave the pull request as draft until these checks are complete.
