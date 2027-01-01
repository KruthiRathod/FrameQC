# FrameQC v0.1.0

Technical inspection, not director/client acceptance. Reads local media without editing it and optionally summarizes explicit, unauthenticated JSON supplements from existing Frame tools.

Requires Python 3.10+ and FFmpeg/FFprobe on PATH (Windows/Linux).
From this folder run:

```
python -m frameqc footage.mov --json qc.json --html qc.html
python -m frameqc footage.mov --report framerate.json --report framesound.json --json combined.json
```

Optional `pip install .` installs the same CLI. Use only new output paths. Existing outputs, symlink inputs, playlist inputs and unsupported suffixes are refused. No shell commands or paths from JSON reports are executed or opened. The file protocol and demuxers are restricted; standalone media only. No network. Report publication uses atomic no-overwrite hardlinks and fails safely on unsupported filesystems. JSON is mandatory, HTML optional; an independently published JSON remains if HTML publication fails.

Actual FFprobe inventory and all ordinary audio/video decoded-frame timestamps, count, audio sample counts, color metadata, and independent full strict FFmpeg decode are measured; source SHA-256 verified before/after. No inferred dropped-frame counts or A/V sync claims. Non-A/V/attached-picture streams HOLD because these checks do not verify them. Per-command timeout defaults to 120 s (max 3600); inventory/JSON size caps apply; long media can HOLD. FFmpeg tools are trusted local dependencies and should be updated for media parsing security.

Recognized supplemental report shapes: FrameSound qc-1, FrameBlack schema 1, FrameRate schema 1, FrameScope schema 1, FrameCompare schema 1, FrameInterlace detection-1, FrameMetadata inspect. Matching supplied source SHA-256 is stronger than a path claim but cannot prove report authorship or honesty. All imports remain unauthenticated and HOLD the aggregate decision, including measurements-only reports; unknown, malformed, mismatched, partial or negative results never count as PASS. Embedded paths are not followed. A bare PASS object is unrecognized. Do not treat this as a signed provenance system. Report values may be private; user chooses disclosure.

Exit 0 = basic checks passed with no supplemental imports; 2 = HOLD, including technical errors or incomplete/untrusted evidence. A PASS is only limited technical evidence, not a guarantee of visual quality, sound quality, expected duration, intended edit, privacy, photosensitivity safety, broadcast delivery compliance, lack of corruption not detected by decoder, or creative approval. No acceptance folder, source write or automated publication.

Tests: `python -m unittest discover -s tests -v`. Synthetic fixtures require FFmpeg. CI configuration runs on Windows/Linux; hosted CI not claimed until actually run.
