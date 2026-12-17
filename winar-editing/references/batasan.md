# Limits

| Subject | Limit |
|---|---|
| `build_project` | 200 shots, 30 minutes |
| `import_media` | 100 files per call |
| `open_folder` | 8 folders per connection, 500 entries per level, subfolders 3 levels deep, video, audio and images only |
| `view_frames` | 12 times per call, 6 separate images |
| One call | answered within 45 s, otherwise it becomes a job; a finished job is kept for one hour |
| Calls | about 10 per second |
| Connected apps | 4 |

## Not possible, and what to do instead

| Wish | Instead |
|---|---|
| Open, save or close a project | Ask the user |
| Choose where the export goes | `export_media` opens the save dialog for the user |
| Delete files on disk | Never possible. `delete_clips` only removes clips from the timeline |
| See a folder the user did not approve | `open_folder` |
| Change account, licence, keys, credits or preferences | Ask the user |
| Frames, transcripts or file names without permission | Work without them, or ask the user to disconnect the app in Winar and allow it the next time |
| Look at several source files in one picture | One `look_at_media` per file |
| AI narration without a voice service key | Text on the picture, or a recorded voice file |
| Edit while the user drags something or Winar's own assistant works | Your call waits by itself |

## When the user says no

After a refused connection Winar does not ask again for 10 minutes. After three refused folders or paid steps the same. Talk
to the user instead of trying other tools. After **Hentikan** (Stop) in Winar: do nothing until the user tells you to go on.
