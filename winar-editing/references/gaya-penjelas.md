# Style "penjelas" (explainer)

For lessons, how-to, product explanations and news. Calm, clear, one thing at a time.

## What Winar adds by itself

| Part | Value |
|---|---|
| Transition where you give none | dissolve, 0.3 s |
| Lower texts (`bawah`) | white on a black box |
| Music | -18 dB, 8 dB lower under speech |
| Sound of a shot under narration | -20 dB |
| Loudness of the whole video | -14 LUFS |
| End card | 3 s, black, large title |

Captions: choose `captions: {"style": "tebal"}`.

## Structure and timing (seconds)

| Part | 30 s | 60 s | 90 s | What it does |
|---|---|---|---|---|
| Hook | 3 | 5 | 6 | The question or the result. Text `judul`, `at: "start"` |
| Problem | 4 | 6 | 10 | Why it matters to this viewer |
| What you need | - | 7 | 10 | Only when there are things or facts to know first |
| Steps | 3 × 5 | 3 × 8 | 4 × 11 | One step per shot. Text `bawah`: number and verb |
| Result or proof | 2 | 6 | 7 | Show it, say little |
| Recap | 3 | 9 | 10 | The steps again in one sentence. Text `sorot` |
| Call to action | 3 | 3 | 3 | `end_card` |

## Language

- Speak to one person. Short sentences, active verbs.
- Say a number only when the viewer needs it.
- Narration explains why; the text on the picture says what.

## Example

[../examples/penjelas-60s.json](../examples/penjelas-60s.json) is the complete `build_project` input for 60 seconds (in
Indonesian). Replace every `media_id` and choose `in` and `out` from the real footage. With a recorded voice put
`"narration": {"media_id": "..."}` on the first shot only, and leave out the other narrations.
