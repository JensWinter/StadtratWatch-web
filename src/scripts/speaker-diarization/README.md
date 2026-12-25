# speaker-diarization

## Purpose

Reads one part of a session's audio (`<session>-audio-<index>.wav`) and writes an RTTM file
(`<session>-speakers-<index>.rttm`) that records which anonymous speaker talks when. It uses
[pyannote](https://github.com/pyannote/pyannote-audio) and runs before `parse-speakers`, which combines the RTTM files of
a session (see the processing order in [HOWTO](../../../docs/guides/HOWTO.md)).

## Usage

### Prepare the audio

This is a preparation step to generate the audio file from the video file. The audio file is used as input for the speaker diarization process.

```bash
DATE=2025-09-29
docker run \
  --rm \
  -v $(pwd)/sessions-media-files/$DATE:/session \
  -w /session jrottenberg/ffmpeg:4.4-scratch \
  -stats \
  -i ${DATE}-video.mp4 \
  -ac 1 -ar 16000 -y \
  ${DATE}-audio.wav
```

Alternative: Generate an mp3 file:

```bash
DATE=2025-09-25
docker run \
  --rm \
  -v $(pwd)/sessions-media-files/$DATE:/session \
  -w /session \
  jrottenberg/ffmpeg:4.4-scratch \
  -stats \
  -i $DATE-video.mp4 \
  -ac 1 -ar 16000 -b:a 256k -y \
  $DATE-audio.mp3
```

### Split the audio into parts

In case the audio file is too large (>5 hrs), it is recommended to split the audio file into smaller segments.

```bash
DATE=2025-09-25
docker run \
  --rm \
  -v $(pwd)/sessions-media-files/$DATE:/session \
  -w /session \
  jrottenberg/ffmpeg:4.4-scratch \
  -stats \
  -i $DATE-audio.wav \
  -f segment -segment_time 14400 -c copy \
  $DATE-audio-%02d.wav
```

### Both steps in one command

The following command combines the two steps into one command. The audio file is generated from the video file and split into smaller segments.

```bash
DATE=2025-09-25
docker run \
  --rm \
  -v $(pwd)/sessions-media-files/$DATE:/session \
  -w /session \
  jrottenberg/ffmpeg:4.4-scratch \
  -stats \
  -i $DATE-video.mp4 \
  -ac 1 -ar 16000 -f segment -segment_time 14400 \
  $DATE-audio-%02d.wav
```

or as mp3 file

```bash
DATE=2025-09-25
docker run \
  --rm \
  -v $(pwd)/sessions-media-files/$DATE:/session \
  -w /session \
  jrottenberg/ffmpeg:4.4-scratch \
  -stats \
  -i $DATE-video.mp4 \
  -ac 1 -ar 16000 -b:a 256k -f segment -segment_time 14400 \
  $DATE-audio-%02d.mp3
```

### Run locally (macOS, GPU)

On a Mac with Apple Silicon, the script runs natively and uses the GPU via PyTorch MPS. This needs Python 3.12 and FFmpeg (`brew install ffmpeg`).

Set up the Python environment once, inside the speaker-diarization directory:

```bash
python3.12 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

The HuggingFace token needs read access, and its account must have accepted the conditions of [pyannote/speaker-diarization-community-1](https://huggingface.co/pyannote/speaker-diarization-community-1). Run from the repository root:

```bash
DATE=2025-09-25
INDEX=00
HUGGING_FACE_API_TOKEN=hf_
src/scripts/speaker-diarization/.venv/bin/python src/scripts/speaker-diarization/speaker_diarization.py \
  sessions-media-files/$DATE/$DATE-audio-$INDEX.wav \
  sessions-media-files/$DATE/$DATE-speakers-$INDEX.rttm \
  $HUGGING_FACE_API_TOKEN
```

## Docker

Build the image from the repository root:

```bash
docker build -t srw-speaker-diarization src/scripts/speaker-diarization
```

Run it with the audio file, the RTTM output file and the HuggingFace token as arguments. Depending on the length of the audio file, this takes several hours. Run from the repository root:

```bash
DATE=2025-09-25
INDEX=00
HUGGING_FACE_API_TOKEN=hf_
docker run \
  --rm \
  -v $(pwd)/sessions-media-files/$DATE:/session \
  -w /session \
  srw-speaker-diarization $DATE-audio-$INDEX.wav $DATE-speakers-$INDEX.rttm \
  $HUGGING_FACE_API_TOKEN
```

The script uses the fastest available device (MPS, else CUDA, else CPU) and logs it as `Device:`. In Docker this is always the CPU.

## Update dependencies

`requirements.txt` pins every dependency for Linux (Docker) and macOS. Change the version in `requirements.in`, then regenerate the pins with [uv](https://docs.astral.sh/uv/) inside the speaker-diarization directory:

```bash
uv pip compile --universal --python-version 3.12 requirements.in -o requirements.txt
```
