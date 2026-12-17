# Workflow in detail

## Start

Call `winar_status` first.

| state | What to do |
|---|---|
| `allowed` | Go on. `permissions` tells whether you may see frames, transcripts and file names. |
| `waiting-consent` | Go on. The next call opens a permission dialog in Winar; waiting is normal. |
| `off` | Ask the user to open Winar and switch on Edit > Preferences > External Connections. Stop. |
| `locked` | Read the text to the user. Stop. |

## Footage

1. `open_folder` with the full path the user gave you. The user approves each folder once.
2. The answer has files of that level only. `list_folder` opens a subfolder, at most 3 levels deep.
3. `import_media` with the refs you need, not with everything. A `bin_name` keeps the Project panel tidy. Files stay where
   they are; nothing is copied.

## Knowing the material

Do this before you plan. All of it is free and runs on the user's computer.

- `run_tool analyze_media` with up to 50 media, then `run_tool media_shots` per video: shots with times and issues (dark,
  blurry, black, frozen).
- `run_tool look_at_media`: up to 6 frames of one source file. Look at the start, the middle and the end of every shot you
  want to use.
- `run_tool transcribe_media` for people talking, then `read_transcript` with `media_id`. Without a speech model Winar says
  `no-model`; then ask the user to install one in the Transcript panel, or work without the words.
- Voice memo as narration: transcribe it too. Captions are made from that transcript.

## Building

`build_project` checks everything before the first edit. When something is wrong nothing is built, and the message names the
shot. Correct that shot and send the whole storyboard again.

Read `warnings` in the result. Usual ones:

| Warning | What to do |
|---|---|
| `shot N: the narration is X s longer than the shot` | Build again with a longer `out`, or a shorter text. |
| `narration_declined` | The user said no. Do not ask again; offer text on the picture or a recorded voice. |
| `narration_unavailable` | No voice service key is set up in Winar. Same offer. |
| `captions: ...` | There is no transcript. Transcribe the voice, then `run_tool add_captions`. |

To build again, call `undo_last_step` first, or the project keeps both sequences.

## Checking

- `view_frames` with `layout: "sheet"`: the first second, the middle of every shot with text, and the end card.
- Look for: text on a face, text that leaves the picture, a black frame, a shot that shows the wrong thing.
- `run_tool qc_check` with `targets` for the length and aspect. `run_tool qc_fix` repairs what is marked fixable.

## Fixing

Search in English: `find_tools {"query": "trim clip"}`. Send exactly the fields of `input_schema`.

| Wish | Tool for run_tool |
|---|---|
| Shorter or longer shot | `trim` with `mode: "ripple"` |
| Other part of the source | `slip` |
| Change a text, a volume, a position | `set_params` |
| Remove pauses or fillers | `shorten_pauses`, `remove_fillers` |
| Version for another platform | `create_social_version` |
| Music on the beat | `cut_to_beats` |
| Same color everywhere | `auto_color`, `color_match` |

## Finishing

Tell the user: name and length of the sequence, what you assumed, what you did not check. Offer the export
(`run_tool export_media`); the user chooses the place.
