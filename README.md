# Track Reader

![Vibe coded](https://img.shields.io/badge/vibe%20coded-yes-blueviolet) ![No sign-up](https://img.shields.io/badge/sign--up-none-success) ![Runs locally](https://img.shields.io/badge/runs-in%20your%20browser-informational)

> **This project is vibe coded.** Claude (Anthropic) wrote the code from plain-language direction by a composer rather than a programmer. See [Vibe coded](#vibe-coded) below for why and how.

## Mission

I am a composer with synesthesia, and I write music to what I see. That gives me a strong sense of intent, but it does not mean I can tell for certain where a piece will fit once it leaves my head. Being able to write a piece does not mean I can see it clearly from the outside, the way you cannot see the tree while standing in the forest. Every ear works differently, and each of us hears intent in our own way. The goal of this tool is to find the common ground: to measure what can be measured, to offer honest best guesses for the rest, and to put the best information forward alongside the music.



A free, no-sign-up, no-ads tool for composers. Drop in a music file and get its tempo, key, key changes, energy arc, a Scriabin color for the key, the notes heard most, and a best guess at the mood and where the music could fit: film, TV, documentaries, games, advertising, online content and tabletop RPGs.

Your audio never leaves your machine. Everything runs in the page, and nothing is uploaded or stored.

## Please read: intended use

This is a free tool for checking **your own music**. Please use it only on tracks you made or have the right to analyze. Do not use it to look at other people's music without permission, to copy, steal or pass off someone else's work, or for any illegal or harmful purpose. The author is not responsible for misuse. This is not legal advice.

## Use it

- **Locally:** download `index.html` and open it in any modern browser.
- **Online:** if GitHub Pages is enabled for this repo, open the Pages link.

Drop in one MP3, WAV, FLAC, M4A, MP4 or OGG file (MP4 and other video files work if they carry an audio track; files over 400 MB are refused). Use **Copy text** to paste the report onto a page, **Save .md** to download it as a markdown file, or **Print report** for a clean one-page plain-text printout (or Save as PDF).

## What it reports

**Measured from the audio**
- Tempo (estimated from the beat pattern; half-time or double-time feel is possible)
- Key and key confidence. The bass line is checked too, so a piece centered on D that uses the notes of C major reads as D dorian instead of C major. That modal reading is a best guess.
- Length
- Average level (RMS in dBFS, not LUFS)
- Energy rating

**Color**
- The Scriabin color for the key's tonic, with the key signature. Major and minor share a color, and published versions of Scriabin's scheme differ slightly on exact hues.
- The same key shown in other documented systems (Newton by pitch, Rimsky-Korsakov by key), plus a common synesthete pattern note. These are artistic or theoretical systems, not biological fact, and they list natural-note tonics only.

**Notes heard most**
- A 12-note chart of how strongly each note is present across the track (measured), with each note's frequency in Hz in standard tuning (A4 = 440 Hz)

**Energy arc and cue points**
- An energy curve showing when a track goes from calm to action: how much is happening (notes and beats), how loud and how bright, measured against that track's own range
- Cue points such as "1:53 energy steps up (Calm to Active)", also "the feel changes" when the sound gets busier, louder or brighter at a similar overall level
- Levels (Calm, Active, Driving, Full intensity) are relative to the track, not absolute

**Key map**
- A simple chord-chart style list of the key changes found (time, key, signature, and the key's role against the home key, such as IV or relative minor). Only clear key moves of 16 seconds or more are listed. It is a key map, not a chord chart.

**Best guess (predicted from acoustic features)**
- A confidence line (Low, Medium or High) with the reasons, for example no clear beat or an unsure key. Sparse, beatless, dark tracks such as ambient or drone pieces get an atmospheric category instead of a rhythmic one.
- Mood words, a "could fit" list by use (film and trailers, TV and streaming, documentary and op-docs, games, advertising, online and social), a length-use note, plus tabletop RPG scenes and a game master blurb
- Sections split where the energy level or the key changes, each with its level, key, Scriabin color and mood word
- Hashtag ideas built from the mood, scenes, tempo and key

## Vibe coded

This project is **vibe coded**. Claude (Anthropic) wrote the code from plain-language direction by a composer rather than a programmer.

**Why it exists:** The author wanted to recycle their back catalog of music for TTRPG use, and to give other composers a simple, free way to describe their tracks by mood, tempo, key and synesthesia color without signing up for anything or paying for a sample-library tool.

**How it was made:** the concept, honesty rules (measured values versus predictions) and feature choices were worked out in conversation first. A visual sketch was approved, and then the code was written. Since then it has been revised from real feedback, for example adding MP4 support, a plain-text report, hashtags and the energy arc after the first version missed a calm-to-action change in one of the author's own tracks.

**What was tested:** the analysis code was run on synthetic tracks (a key change at 92 BPM, and calm, arpeggio and driving-theme sections at 133 BPM, including a version where the sections have equal loudness), and the page was checked end to end in a headless browser. It has been tried on a handful of real tracks by the author, including a 22 minute piece with four movements, but not on a library of real music yet. The mood, scene and "could fit" lists come from a small set of mood categories, so treat them as starting points, not verdicts. Mood and scene suggestions are heuristics and will sometimes be wrong. Expect rough edges and please open an issue when it misreads a track.

## License

MIT. See [LICENSE](LICENSE).
