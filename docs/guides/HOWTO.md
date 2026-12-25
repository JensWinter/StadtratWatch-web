## Mandatory processing order

Run the processing pipeline in this order. Later steps depend on files produced by earlier steps. Each script's README documents its usage.

1. [`scrape-oparl`](../../src/scripts/scrape-oparl/README.md) - fetch current OParl data. On a machine without a local snapshot, run
   [`fetch-oparl`](../../src/scripts/fetch-oparl/README.md) first: it mirrors the published snapshot into
   `data/oparl-magdeburg/`, so the incremental scrape resumes from it.
2. [`download-paper-files`](../../src/scripts/download-paper-files/README.md) - download the PDF documents linked to the council meetings of a year.
3. [`generate-paper-assets`](../../src/scripts/generate-paper-assets/README.md) - convert scraped OParl data into the internal paper assets. Needs the downloaded PDFs (step 2) for the file sizes.
4. [`generate-oparl-derivatives`](../../src/scripts/generate-oparl-derivatives/README.md) - precompile the committed OParl derivates (`paper-index.json`, `paper-reference-map.json`) the Astro build consumes.
5. Video processing steps:
   1. [`speaker-diarization`](../../src/scripts/speaker-diarization/README.md) - detect who speaks when in the session audio.
   2. [`parse-speakers`](../../src/scripts/parse-speakers/README.md) - combine speaker diarization data for the session.
   3. [`scan-voting-images`](../../src/scripts/scan-voting-images/README.md) - extract voting results from session screenshots.
   4. [`check-paper-references`](../../src/scripts/check-paper-references/README.md) - report votings whose Drucksachennummer
      is not in OParl.
   5. [`extract-speeches`](../../src/scripts/extract-speeches/README.md) - cut the session audio into one MP3 per speech.
   6. [`speech-to-text`](../../src/scripts/speech-to-text/README.md) - generate speech transcriptions.
   7. [`detect-ai-text`](../../src/scripts/detect-ai-text/README.md) - optional, manual step: after transcripts are corrected and before committing
      session data, run a Pangram-based AI-text check on redaction-selected speeches.
6. [`generate-image-assets`](../../src/scripts/generate-image-assets/README.md) - create voting visualization image assets from processed session data.
7. [`generate-paper-votings`](../../src/scripts/generate-paper-votings/README.md) - assign the scanned votings to papers by their Drucksachennummer and write the per-paper voting assets.
8. [`index-search`](../../src/scripts/index-search/README.md) - rebuild the Typesense search index after all paper, speech, and asset data is available.

## Extract text from paper files (Tika)

Build the image from the repository root:

```bash
docker build -t srw-tika -f docker/tika-batch-extract.Dockerfile .
```

When running the container, the input and output folders have to be provided as volume mounts. The input folder should contain the pdf files to be processed. The output folder will contain the extracted text files.

```bash
docker run \
  --rm \
  -v $(pwd)/output/papers/2026:/input \
  -v $(pwd)/output/papers/2026-extracted:/output \
  srw-tika
```

## Web App

Build the image from the repository root:

```bash
docker build -t srw-stadtratwatch-web -f docker/stadtrat-watch-web.Dockerfile .
```

Run it:

```bash
docker run --rm -p 8080:80 srw-stadtratwatch-web
```
