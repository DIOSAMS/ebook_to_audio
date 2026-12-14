# ebook_to_audio

Turns a Vietnamese EPUB into an audiobook. It uses
[VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS) v3 Turbo and runs on your own machine's CPU.
Each chapter becomes an MP3, and the chapters are then joined into one M4B with chapter markers.

The tool ships as a Python wheel, `vieneu-audiobook`, with two commands:

| Command | What it does |
| --- | --- |
| `vieneu-audiobook` | Reads the EPUB, cleans the text, and renders one MP3 per chapter |
| `vieneu-audiobook-join` | Joins the chapter MP3s into one `.m4b`, in the EPUB's chapter order |

## Layout

```
ebook_to_audio/
└── vieneu-audiobook-package/      packaging only (pyproject.toml + README)
    ├── pyproject.toml             builds the wheel from ../vieneu-audiobook/*.py
    ├── README.md                  full usage, options, speed notes
    └── dist/
        └── vieneu_audiobook-0.1.0-py3-none-any.whl   the built wheel to share
```

The source scripts (`epub_to_audiobook.py`, `join_m4b.py`) are **not** in this repo. At build
time they are pulled in from `vieneu-audiobook/`, a folder next to `vieneu-audiobook-package/`.
The wheel in `dist/` already contains them.

## Quick start

You need Python ≥ 3.10, with **ffmpeg** and **ffprobe** on the PATH. The first run downloads
the model weights from HuggingFace, so it needs internet access once.

```bash
# install (CPU)
uv tool install vieneu-audiobook-package/dist/vieneu_audiobook-0.1.0-py3-none-any.whl
# or for an NVIDIA GPU (Linux): add the [cuda] extra
uv tool install "vieneu-audiobook-package/dist/vieneu_audiobook-0.1.0-py3-none-any.whl[cuda]"

vieneu-audiobook book.epub --list               # list the chapters
vieneu-audiobook book.epub --dry-run --all      # check the cleaned text first
vieneu-audiobook book.epub --all                # render the whole book
vieneu-audiobook-join book.epub --title "Book title" --author "Author"
```

Output goes to `audiobook/<epub name>/`, next to the EPUB. Each chapter is written as
`<number>_<title>.mp3`, and `stats.csv` records each chapter's time and real-time factor (RTF).
Chapters that already exist are skipped, so you can stop a run and resume it with the same
command. The joined book is `audiobook/<epub name>.m4b`.

See [`vieneu-audiobook-package/README.md`](vieneu-audiobook-package/README.md) for:

- chapter ranges (`--from` / `--to`)
- voices and thread count
- per-book fixes in a `<epub stem>.fixes.json` file
- speed figures

## Building a new release

From `vieneu-audiobook-package/`, with the source in `../vieneu-audiobook/`:

1. Bump `version` in `pyproject.toml`.
2. Run `uv build --wheel`.
3. Share `dist/vieneu_audiobook-<version>-py3-none-any.whl`.
