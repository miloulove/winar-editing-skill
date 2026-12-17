# Storyboard rules

## Order of work

1. Write one sentence: what should the viewer know or do at the end?
2. Choose the structure: hook, body, recap or proof, call to action.
3. Pick a picture for every idea. Use only ranges you have seen in `media_shots`, `look_at_media` or `read_transcript`.
4. Add up the lengths: sum of `out - in`, plus 3 seconds for an `end_card`.

## Shot lengths

| Style | Usual shot | Most |
|---|---|---|
| promo | 1-2.5 s | 4 s |
| vlog | 2-6 s | a whole sentence |
| penjelas | 4-9 s | 12 s |
| polos | what the content needs | - |

A still image needs 3-5 s. Give it `in: 0` and `out` = how long it is shown.

## Speech

- Start 0.1-0.2 s before the first word and end 0.2 s after the last one. Never cut inside a word.
- Narration as `text`: one paid voice for the whole script, confirmed once. About 2.3 words per second, so a shot of 8
  seconds holds 18 words.
- Narration as `media_id`: free. One recording per shot, or one long recording on the first shot. A long recording runs on
  under the next shots; do not give those shots their own narration.
- Winar lowers the sound of a shot under narration, and the music under speech. You do not have to.

## Text on the picture

- At most 7 words. Long enough to read twice: 1.5 s at least.
- `judul` = large title, `bawah` = lower third, `sorot` = highlighted words.
- `at: "start"` shows it for the first 3 seconds, `"whole"` during the whole shot.
- Do not repeat the caption. With captions on, text gives the key word, not the sentence.

## Before you send it

- Every `media_id` comes from `import_media` or `list_media`.
- No source range is used twice.
- The first shot is the strongest picture.
- The total fits the platform: up to 60 s for short videos.
