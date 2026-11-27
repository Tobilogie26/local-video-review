# Local Video Review Desk

A small, dependency-free review desk for video editors. Clients and editors watch the **original export straight from disk** (no upload, no recompression) and leave **timecoded notes, drawings and replies**. Built for an AI-assisted editing workflow: an assistant (e.g. Claude) reads the notes, applies the changes and replies in the same thread.

Why: cloud review tools recompress video, so lip sync, small text and color can't be judged reliably. This runs locally on `127.0.0.1` with Python's standard library only.

## Run

```bash
python3 review_desk.py serve          # http://localhost:8790/
REVIEW_MEDIA_ROOTS=~/Movies:/Volumes/Work python3 review_desk.py serve
```

## Add a video and read notes

```bash
python3 review_desk.py video acme cut-v3 '{"quelle":"/Users/me/Movies/cut_v3.mp4","code":"ACME#D001","fassung":"v3","hook":"H1","titel":"Spring ad v3"}'
python3 review_desk.py notizen acme --offen
python3 review_desk.py antwort acme <note-id> "Fixed in v4"
```

Notes are stored as JSON files in `REVIEW_DATA` (default `~/.review-desk`). Only media files inside `REVIEW_MEDIA_ROOTS` are served, and write requests must come from the same origin.

The UI is currently in German.

## License

MIT
