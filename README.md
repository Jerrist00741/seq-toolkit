# SeqToolkit

A tiny offline DNA/RNA sequence toolkit. Paste a sequence, get composition,
reverse complement, transcription, translation and motif search — all in the
browser, no server, no upload.

## Features

- Accepts plain sequence or FASTA input (headers ignored); `U` is treated as `T`
- Composition: length, GC%, and A/T/G/C/N counts
- Reverse complement
- Transcription (DNA → RNA)
- Translation in frame 1 with the standard genetic code (`*` = stop codon)
- Motif search with 1-based positions (overlapping matches included)
- Invalid characters are flagged, not silently dropped

## Use

Open `index.html` in any browser. No build step, no dependencies.

## Why this exists

Built during MLH Global Hack Week: Open Source Week (Dec 2026) as a small,
genuinely useful tool for anyone who works with sequences and just wants a
quick answer without installing anything.

## License

MIT — see `LICENSE`.
