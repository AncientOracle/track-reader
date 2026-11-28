# Track Reader

![Vibe coded](https://img.shields.io/badge/vibe%20coded-yes-blueviolet) ![No sign-up](https://img.shields.io/badge/sign--up-none-success) ![Runs locally](https://img.shields.io/badge/runs-in%20your%20browser-informational)

A free, no-sign-up, no-ads tool for composers. Drop in a music file and get its tempo, key, section timeline, a Scriabin color for the key, and a best-guess mood and TTRPG scene description. Useful for tagging music for tabletop game masters, film, TV and sync.

Your audio never leaves your machine. Everything runs in the page, and nothing is uploaded or stored.

## Use it

- **Locally:** download `index.html` and open it in any modern browser.
- **Online:** if GitHub Pages is enabled for this repo, open the Pages link.

Drop in one MP3, WAV, FLAC, M4A or OGG file. Use **Copy text** to paste the report onto a page, or **Print report** for a one-page printout (or Save as PDF).

## What it reports

**Measured from the audio**
- Tempo (estimated from the beat pattern; half-time or double-time feel is possible)
- Key and key confidence
- Length
- Average level (RMS in dBFS, not LUFS)
- Energy rating

**Color**
- The Scriabin color for the key's tonic. Major and minor share a color, and published versions of Scriabin's scheme differ slightly on exact hues. This is one documented system, not a universal standard.

**Best guess (predicted from acoustic features)**
- Mood words, scene suggestions, a game master blurb and a film/sync note
- A section timeline with each section's key, color and mood word

## Vibe coded

This project is **vibe coded**. Claude (Anthropic) wrote the code from plain-language direction by a composer rather than a programmer.

**Why it exists:** The author wanted to recycle their back catalog of music for TTRPG use, and to give other composers a simple, free way to describe their tracks by mood, tempo, key and synesthesia color without signing up for anything or paying for a sample-library tool.

**How it was made:** the concept, honesty rules (measured values versus predictions) and feature choices were worked out in conversation first. A visual sketch was approved, and then the code was written.

**What was tested:** the analysis code was run on one synthetic track (a D major to A-flat major arpeggio at 92 BPM), and the page was checked end to end in a simulated browser. It has not been tested on a library of real music yet. Mood and scene suggestions are heuristics and will sometimes be wrong. Expect rough edges and please open an issue when it misreads a track.

## License

MIT. See [LICENSE](LICENSE).
