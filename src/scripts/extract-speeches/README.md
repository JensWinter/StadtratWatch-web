# extract-speeches

## Purpose

Reads a session's `session-speeches-<session>.json` and the session audio (`<session>-audio.mp3`) and cuts one MP3 per
speech, skipping the speeches of the chairperson. The MP3s are the input for `speech-to-text` (see the processing order
in [HOWTO](../../../docs/guides/HOWTO.md)).

## Usage

The script runs in Docker only (it needs `ffmpeg` and `jq`). The mounts are its arguments:

| Mount                    | Description                                         |
| ------------------------ | --------------------------------------------------- |
| `/session-speeches.json` | The session's speeches file (read-only).            |
| `/session-audio.mp3`     | The unsplit audio of the whole session (read-only). |
| `/output`                | Directory the MP3s are written to, one per speech.  |

## Docker

Build the image from the repository root:

```bash
docker build -t srw-extract-speeches src/scripts/extract-speeches
```

Run it:

```bash
SESSION=2025-05-22
docker run \
  --rm \
  -v $(pwd)/output/sessions-scan-results/$SESSION/session-speeches-$SESSION.json:/session-speeches.json:ro \
  -v $(pwd)/sessions-media-files/$SESSION/$SESSION-audio.mp3:/session-audio.mp3:ro \
  -v $(pwd)/output/speeches/$SESSION:/output \
  srw-extract-speeches
```
